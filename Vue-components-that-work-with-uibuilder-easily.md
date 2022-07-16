While you can use any VueJS component with uibuilder, not all Vue components are built to the best standards. There is often an assumption that you will be using a build step and/or a stand-alone Vue app rather than the amazing data-driven Node-RED/uibuilder approach. 😁

The components listed on this page have been proven to work with Node-RED and uibuilder by various contributors and links to original forum threads or other locations are provided when feasible. These are in no particular order, I'll probably try to create some structure when there are enough entries to make it worth-while.

PLEASE feel free to contribute to this page directly. The only rules are to follow the same layout and only add information relevant to the use of VueJS with Node-RED and uibuilder.

### Frameworks

* [Quasar](https://quasar.dev/start/umd) - comprehensive Vue v3 framework that follows Google Material Design. The UMD variant works without a build-step. [Example](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Vue-v3-Highcharts-(no-build))
* [bootstrap-vue](https://bootstrap-vue.org/) - an early inclusion with uibuilder itself because it works without any build-step needed and provides a great baseline for visuals and a large number of useful components. Only works with Vue v2 (as at July 2022).
* [Primevue](https://www.primefaces.org/primevue/) - a UI framework for Vue. The IIFE (script tag) version of the libraries work without a build step. Seems to delight in making you separately load all of the components and CSS files. [Thread](https://discourse.nodered.org/t/nubie-using-components-in-uibuilder/63234/5)

### Charting

* [Apache ECharts](https://github.com/ecomfe/vue-echarts) - Official VueJS support. Works with Vue v2 & v3. Note that you have to set the height of the containing `div` and possibly the background colour too. [37 chart types](https://echarts.apache.org/examples/en/index.html) as at July 2022. [v3 example](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Vue-v3-Apache-ECharts-(no-build))
* [vue-highcharts](https://github.com/highcharts/highcharts-vue) Official VueJS support from Highcharts. WARNING: Not free for commercial use. Works with Vue v2 & v3. While not well documented, can be used just by loading via a script link (no build needed). [Vue v2 example](https://jsfiddle.net/BlackLabel/ukc2kqnb/), [v3 example](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Vue-v3-Highcharts-(no-build)).
* [vue-chartkick](https://chartkick.com/vue) - supports chart.js, Google charts and Highcharts. Can be included via a script tag.
* ~~[vue-chartjs](https://vue-chartjs.org/) - a wrapper just for chart.js.~~ ~~Can be included via a script tag~~ May no longer be the case, there are no instructions to do so any more. 
* [ChartJS (direct)](https://www.chartjs.org/) - Simple chart library. 8 chart types. Works with ESM, plain JS or with module loaders. Urgh - setting the chart canvas background colour for ChartJS is horrid! [Vue v3 example](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Vue-v3-Chartjs-(no-build)) (Many thanks to [Fabio Marzocca](https://github.com/fmarzocca) for this example).
* [vue-canvas-knob](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/vue-knob-for-uibuilder) - gauge/knob.
* [vgauge](https://github.com/amroessam/vgauge) - a Vue wrapper around [GaugeJS](https://github.com/bernii/gauge.js/). Can be used without a build step by including via script tag. [Thread](https://discourse.nodered.org/t/uibuilder-include-component/57884/10).

### Other

* [vue3-sfc-loader](https://github.com/FranckFreiburger/vue3-sfc-loader). Load .vue files directly. Vue v2 & v3. [Example](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Setup-and-use-a-component-in-uibuilder-with-Vue3-and-vue3-sfc-loader).
* [vuex](https://vuex.vuejs.org/) - store/state management for VueJS. [Thread](https://discourse.nodered.org/t/need-help-with-uibuilder-vuex-and-map-helpers/52445). NOTE: Now in the process of being replaced by [Pinia](https://pinia.vuejs.org/) which works with both Vue v2 and v3.
* [Vue Router](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Using-Vue-Router) - Single-page app "page" routing. [Vue3 Example](https://flows.nodered.org/flow/f930d699a09ed0ab52a2157570db5d71).
* [vue-cal](https://antoniandre.github.io/vue-cal/) - calendar component. Works with build step or script link. [Thread](https://discourse.nodered.org/t/nubie-using-components-in-uibuilder/63234/3).
* [vue-bottom-navigation](https://github.com/unborn-andy/uib-template-bottom-navigation) - Out of the box, this component was not very friendly. However, uibuilder friend [unborn-andy](https://github.com/unborn-andy) wrote up the process. Thanks Andy. [Thread](https://discourse.nodered.org/t/uibuilder-and-vue-bottom-navigation/57822).
* [http-vue-loader](https://github.com/FranckFreiburger/http-vue-loader) - Load .vue files directly. Vue v2 only. [Example](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Dynamically-load-.vue-files-without-a-build-step).


## JavaScript Libraries

Not VueJS components but instead are plain JavaScript libraries that work with VueJS, Node-RED and uibuilder.

* [PrismJS](https://prismjs.com/) - lightweight, extensible syntax highlighter. [Thread](https://discourse.nodered.org/t/uibuilder-how-to-add-and-use-prism-with-uibuilder/57626/7?u=totallyinformation) (shows how to get it working).
* [video.js](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Using-Video.js-with-uibuilder-and-VueJS) - Embedded video player.
