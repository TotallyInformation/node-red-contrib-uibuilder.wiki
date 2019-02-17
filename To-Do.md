# Completed

See the [Change Log](/TotallyInformation/node-red-contrib-uibuilder/blob/master/CHANGELOG.md) for details of what has been completed

# Priority

These are things that need fixing or doing next.

* [x] Identify all occurrences of `<userDir>/uibuilder/` and replace with a single configuration variable. Same for `<userDir>/uibuilder/<url>`. Preparation for allowing these locations to be moved. Specifically to allow better handling of projects.
* [ ] Add npm processing

   * [ ] Install FE frameworks into `userDir`
   * [ ] For `<userDir>/uibuilder/<url>`:

      * [ ] `npm init -y` (or copy template) to create `<userDir>/uibuilder/<url>/package.json`. Also copy template webpack config file and install webpack if needed.
      * [ ] `npm build` if a build script is available in package.json
      * [ ] `npm update` maybe have an `npm outdated` check as well (can return json if needed).

# Next Gen Thoughts

* [ ] Add flag to make use of nodeAuth optional.
* [ ] Add expandable "Advanced Properties" section in the admin ui. Move the flags into it.
* [ ] Replace comment block at top of index.js & uibuilder.js with [link to WIKI](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Front-End-Library---available-properties-and-methods).
* [ ] Split loading of libraries (moon, etc) to limit the number of paths added to ExpressJS - allowing for lower overheads when using different libraries for different endpoints.
* [ ] Apply Babel to uibuilderfe.js to allow it to use ES6 with backward compatibility.

  Note the current need for an `endsWith()` polyfill for IE11.

* [ ] Add some known FE libraries, allow these to be selected, triggering install if needed, add the correct source links to the initial templates - or at least show the correct source links in the admin ui.

  * Likely libraries: jQuery, VueJS (and bootstrap-vue), RiotJS, MoonJS, REACT, UmbrellaJS, Picnic.CSS

* Add build steps and devDependencies to allow for build steps when adding components.

* Standardise data schema for components. Provide an element ID. Allowing a msg to be sent to a specific instance of a component.
* Create some standard component names. Allowing for standards across multiple libraries.
* Create some standard components in one of the libraries. Probably VueJS now it has matured a lot.

* [ ] Review socket security - ensure that it works, provide example middleware.

* Split back-end code so that library/path loads are moved to a configuration node, allowing it to be used by multiple uibuilder node instances without having to re-run.

  Not sure about this now. I think that it may be better to stick to a single node per endpoint.


# In progress

These are things that have been started but I'm not quite happy to fully sign off as yet. They probably need further enhancing.

* [x] Edit front-end files (index.js|html|css, etc) from the Node-RED admin ui properties window.

  Started in alt. branch. Documented in [Issue #43](https://github.com/TotallyInformation/node-red-contrib-uibuilder/issues/43). Note that all (text-based) files in the appropriate src folder will be exposed.

* [ ] Allow passing of code & css from the backend.

  This is live but only in a very simplistic way. Suggested enhancements:

  - Passed code should _replace_ the previous.

    Currently, it is always added. Needs an ID adding.

* [ ] Add example flows to the Node-RED library. Started, 2 already added.

* Security:

  Specifically, security for Socket.IO. See the Security Design WIKI page for details.

# Enhancements

These would be nice to do at some point and would make the node more robust and a easier to use in places.

Please feel free to contribute a pull request if you would like to.

- 

- Add instance source folder location edit field to admin interface to allow it to go somewhere different. Thanks to @Thomseeen for raising this in [Issue 44](https://github.com/TotallyInformation/node-red-contrib-uibuilder/issues/44).

- Extend middleware hook feature to allow for different middleware for each node instance
  instead of one for all instances.

- Add validation to `url` setting

  Allow A-Z, a-z, 0-9, _, - and / only. Limit to 50 characters (maybe less).

  Maybe try to use ExpressJS path list. ~~Otherwise will probably need a breaking change to move the setting to a configuration node.~~ Module instance list being maintained (see edit branch for code) - not as comprehensive as the Express path list however.

- Add safety validation checks to `msg` before allowing it to be sent/received to/from front-end

  Started: script/style is removed if disallowed in settings, uibuilder control msgs dropped (since v1.0.0)

- See [Security Design in the WIKI](Security-Design). ~~Add integrated ExpressJS security to Socket.IO~~

- See [Security Design in the WIKI](Security-Design). ~~Process `httpNodeAuth`~~

- Add ability to auto-install missing modules.

- Use webpack to "compile" resources into distribution folders upon (re)deployment -
  allowing for the use of more resource types such as: less/scss; UI frameworks such as Bootstrap, Foundation, Material UI; jsx or other dynamic templating; front-end frameworks such as VueJS, Angular or REACT.

- If using `dist` code, Add a check for new file changes in local `src` folder

# Possibilities for further thought

These are random thoughts that might make it into the To Do list but really need more thought before committing to them.

- Think about replacing default jQuery with VueJS & bootstrap-vue?

- Investigate replacement of JQuery with something lighter

  JQuery is included as a dependency but its use is entirely optional. So not really making a big impact.

  Possible options:

  - [UmbrellaJS](https://www.npmjs.com/package/umbrellajs)

- Rethink security - ensure both pages and sockets are secured. Allow for external authentication and authorisation. Allow for secure JWT-based approaches.

- Investigate replacement of Socket.IO with something lighter.

  Maybe SockJS though it would probably also need some plugins to that we get unique channels for each uibuilder instance (maybe)

- Add sender IP address when sending msg from browser - so that Node-RED can
  differentiate where things are coming from.

  The `_socketId` obviously already identifies the originator technically but additional info might be helpful.
  _Possibly make this optional. Maybe have other optional data too such as device_

- _(Maybe compile template resources to dist folder?)_

- _We might need to add some checks for updated master templates? Maybe issue a warning? Not sure._

- Auto-create an index page with links to each uibuilder instance.

  - [ ] Add a `RED.httpNode.get` function to the module.exports - started - see editor branch.
  - Allow use as API, returning JSON instead of a web page.
  - Could add a description field to the node.
  - NOTE: uibuilder started tracking installed instances with their url's in the editor branch.

- Maybe create a webworker version of `uibuilderfe` -
  That would enable reading of response headers for a more reliable pickup of the ioNamespace.

  Would keep it as a separate version as it only works with newer browsers.

  Is there a way to discover whether webworkers are available? Or to have a fallback?

- Layout creator

  Have something that allows layouts to be easily created direct from Node Red. Almost certainly would require tying to a specific library like VueJS. Something like [vue-grid-layout](https://jbaysolutions.github.io/vue-grid-layout/) might be a good starting point. More examples can be seen at [this list](https://vuejsexamples.com/tag/drag/).