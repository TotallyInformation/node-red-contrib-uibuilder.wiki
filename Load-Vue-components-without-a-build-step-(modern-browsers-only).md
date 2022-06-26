In the WIKI article [Dynamically load .vue files without a build step](./Dynamically-load-.vue-files-without-a-build-step), we show you how to load `.vue` files without needing to build them (Vue v2 only, for v3, see [this page using vue3-sfc-loader](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Setup-and-use-a-component-in-uibuilder-with-Vue3-and-vue3-sfc-loader).

> Note that this approach also works with Vue v3 as well as v2.

In this article, we show you how to use a modern browser to do something similar using HTML `modules`.

In order to do this, you will need to write the Vue component in pure JavaScript.

### `mycomponent.js`

```javascript
export default {

    template: `
       <div>
          <p>Ooh, my very own Vue component!</p>
          <p>Some more stuff.</p>
       </div>
    `,

    props: { ... },
    data: { ... },
    computed: { ... },
    methods: { ... },
}
```

To load this, in your app javascript file:

### `index.js`

```javascript
import mycomponent from './mycomponent.js'

// Define the VueJS app
var app1 = new Vue({
    el: '#app',

    components: {
        mycomponent
    },

    ...
})
```

### `index.html`

```html
    <div id="app">
       <mycomponent></mycomponent>
    </div>

    <!-- Load the front-end libraries & code -->
    <script src="../uibuilder/vendor/socket.io/socket.io.js"></script>
    <script src="../uibuilder/vendor/vue/dist/vue.js"></script>
    <script src="./uibuilderfe.min.js"></script>
    <script type="module" src="./mycomponent.js"></script>
    <script type="module" src="./index.js"></script>

    <script nomodule>
        document.getElementById("app").innerHTML = "Your browser doesn't support JavaScript modules :(";
    </script>
```

Note how the last 2 javascript files are loaded as `type="module"`. Without this, the above will not work. Also note the `nomodule` entry for telling users that this doesn't work with older browsers (IE11, we're looking at you!).

## Other approaches

http-vue-loader and vue3-sfc-loader are already mentioned and allow you to directly load `.vue` files.

Another alternative is to use a "build step". This uses a build tool such as Snowpack, Webpack, etc. to build the component. This needs an extension to the chosen build tool that understands `.vue` files and "compiles" them to a stand-alone javascript file that you either load via a script tag in your HTML or fall back to in the `nomodule` part of your HTML (using the module version above for browsers that support them):

```html
<script nomodule src="/dist/build.js"></script>
```

Of course, if using a build step, you might choose not to use modules at all. However, they are the future of JavaScript so are worth getting to grips with.

Build tools may also be able to output multiple versions. So if you are going to the bother of setting one up, maybe consider outputting both pre-compiled module and non-module versions. Module versions are often designated with `esm` (ECMA Script Module) and non-module versions `umd` (Universal Module Definition). IIFE (Immediately Invoked Function Expression) is another acronym sometimes mentioned, a library built with IIFE can be loaded directly in an HTML `<script src="...">` tag.