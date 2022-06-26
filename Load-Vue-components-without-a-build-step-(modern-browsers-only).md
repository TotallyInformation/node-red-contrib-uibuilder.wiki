In the WIKI article [Dynamically load .vue files without a build step](./Dynamically-load-.vue-files-without-a-build-step), we show you how to load `.vue` files without needing to build them (Vue v2 only, for v3, see [this page using ]().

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

## A better approach

In order to avoid issues with older browsers, you would need to use webpack to build the component which you can do by using a `.vue` file instead and running it through webpack to output a stand-alone javascript file that you fall back to in the `nomodule` part.

```html
<script nomodule src="/dist/build.js"></script>
```