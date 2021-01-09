Is there something in this list you would like to see prioritised? Is there something you could help with? Please get in touch via the [Node-RED forum](https://discourse.nodered.org/), raise an issue here on GitHub or contact me via the #uibuilder channel in the Node-RED slack.

# Completed

See the [Change Log](/TotallyInformation/node-red-contrib-uibuilder/blob/master/CHANGELOG.md) for details of what has been completed

* [x] Refactoring - completed in v3 (security branch)

  * [x] Move `nodes/templates` to root folder
  * [x] Move `nodes/src` and `nodes/dist` to `root/front_end`
  * [x] Move `nodes/icons`?


# To Fix

* [Minor] *Documentation*: Add clarity to what happens with the template files when creating a new instance. Also what happens to them when you change the url for an existing instance.
* [Minor] Admin ui/uiblib.checkInstalledPackages: Pass package file read errors back to admin ui. Currently only shows in Node-RED log. Partially complete - info is shown in browser dev console.
* [Minor] Admin ui: In file editor, cannot currently edit files in sub-folders of src/dist. Also cannot create/delete/rename sub-folders.
* [Minor] Admin ui: In file editor, cannot currently rename files.
* [Minor] Admin ui: In file editor, none-text files cannot be handled but we want them so we can upload/rename/delete them.
* [Minor] Admin ui: Improve admin user notifications for install/remove packages

# Next steps

* [ ] **In progress** Partially completed in v3. Create a security capable version - with built-in websocket security - logon/logoff/session management/user verification/token creation & refresh.

* [ ] Create end-to-end comprehensive security example. Including:

    - Login page
    - Logout button
    - Session timeout
    - Websocket security
    - Link to ExpressJS authentication schemes
    - Page authorisation (group & user level)

* [ ] Add `react` function to uibuilderfe. To make it easier to for beginners to return a value to Node-RED on change or on click without needing any extra code. Really want to be able to return the source element ID if possible.
* [ ] Maybe retain last incoming msg.topic and automatically use when sending unless overwritten.
* [ ] Replace dummy middleware functions and instead test for whether the variable is a function - this saves adding ExpressJS paths where none are actually needed. (Partly completed)
* [ ] Add index web page for the `common` folder.
* [ ] Add instance root folder rename when url is changed. Saves confusion about "losing" code.
* [ ] Add ability to select from different template files. Admin UI will need a selector.
* [ ] Create a [Progressive Web App](https://web.dev/what-are-pwas/) (PWA) capable version with [Service Worker](https://developers.google.com/web/fundamentals/primers/service-workers) [Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers).
  
  Enabling semi-offline use so speeding up the whole interface after the first load.
  Also makes more native app-like features available such as mobile content sharing & badges, background downloading, etc.

  Note that service workers don't have access to the DOM but they do act as a network proxy. Global state is not maintained but
  IndexedDB is available for persistence. They don't work on older browsers. See the [Mozilla Service Worker Cookbook](https://serviceworke.rs/)

  Websockets can't be used in a service worker but [Web Push](https://developers.google.com/web/fundamentals/push-notifications) 
  is available for notifications & might be an interesting additional node for uibuilder. 
  See the [push demo from Mozilla](https://serviceworke.rs/push-payload_demo.html). Push payloads can include JSON and binary.

  [Workbox](https://developers.google.com/web/tools/workbox) - library for adding offline support.

  [fxos-components/serviceworkerware](https://github.com/fxos-components/serviceworkerware#serviceworkerware): An Express-like layer on top of Service Workers to provide a way to easily plug functionality.

### Admin UI

- [ ] Relax restrictions on ACE editor file-types so that more can be edited. I can't currently find a way to list the available modes. So I may have to provide an "other" selection to let ACE guess the mode.

- [ ] Add option to allow new front-end code files to be input via inbound msg.

   Allows a flow to read a file and save to the server. Optional because it could be a security issue.
   Allow folder name as well as file name.

- [ ] Make the project, src and dist folders selectable so that they can be anywhere (advanced only).

- [ ] Add (advanced) Option to select from default templates.

- [ ] Add (advanced) flag to make use of project folder optional.

- [ ] Allow (advanced option) use of a NEW ExpressJS app (rather than reusing RED.httpNode) - 
  giving the ability to have extra control, use a different port and separate security.

- [ ] Add option to keep backups for edited files + button to reset to backup + hide backup files

- [ ] Add npm package delete confirmation - probably via std NR notifications
- [ ] When adding a package, make sure that the input field gets focus & add <keyb>Enter</keyb> & <keyb>Esc</keyb> key processing.

- [ ] Add subfolder support for dist and src, possibly for the instance root as well.

- [ ] Add all instances endpoint folders

- [ ] Add file rename.

- [ ] Add file upload and more flexible delete and rename - to allow non-text files (e.g. images) to be managed.

- ?? Can we add the current nodes URL to the info panel? ?? 
      [See 'Read node data from node-info panel'](https://discourse.nodered.org/t/read-node-data-from-node-info-pane/10210/5)
 
- Deleting one of the template files will reset it to the default if the copy flag is enabled in the main properties.
 
- Add validation hints for users

- Use `https://api.npms.io/v2/package/<packageName>` to highlight installed modules that have updates

- Add a "Build" button, disabled by default. uibuilder will check whether there is a `package.json` file in the `<uibRoot>/<uibUrl>` folder 
  and whether it contains a script called "build". If that exists, the build button will be enabled.

     This will need you to have followed the [build instructions in the WIKI](https://github.com/TotallyInformation/node-red-contrib-uibuilder/wiki/Using-VueJS-with-Webpack). Or to have come up with some other build process.

    - Add example webpack build file.

- Allow change of uibuilder.url to:
   - Copy (or rename?) current folder to new folder

- Provide template package.json file to go into `<uibRoot>/<uibUrl>` - provided automatically if user creates a file called package.json.

* File editor needs to handle file uploads.
* File editor needs to handle sub-folders for src & dist only.
* File editor needs to handle common folder not just the instance folder.
* Deal with instance folders build script if found.
* Build script processing needs the ability to do npm handling for the instance folder not just for userDir.

## New Ideas

* Method to import/export front-end files. Needs ZIP/Unzip functions at the back-end.

* Expose the uibuilder's `docs` folder as a url so that the docs can be viewed in Node-RED

* Define msg.uib property as reserved. To allow for comms to specific component types and html ID's.

   * uibuilderfe: If msg.uib present on incoming normal msg, don't include in normal msg event. Will be used in
         dedicated uib components to allow a Dashboard-like experience.
   * ? May need new nodes to make comms easier ?

* New node: allowing a socket.io "room" to be defined. Will need to pick a current main instance from a dropdown (using API)

   * Change FE to allow for rooms.

* New node: cache - see WIKI cache page for details.

* Node(s) for specific web components. Possibly allowing the component to be pushed over ws. [Ref.1](https://markus.oberlehner.net/blog/distributed-vue-applications-pushing-content-and-component-updates-to-the-client/)

## Maybe

- FE - special control msg to create a new channel or room - to be used for components. Could be a separate node.
- FE - add function to reload the page - allow for a control msg to do so.

- BE - new node - "component" - Define a component to load {name, file/url, (schema)}. Trigger FE to lazy load the component on new (re)connection. Create socket.io channel

- Allow folder name to be independent of uibuilder.url?

- Consider option to expose both `src` and `dist` folders to the web server. Switchable.

    Not directly related to this feature set but probably quite useful anyway as it would allow admins to switch between them. 

- Add GIT processing?
   - Is git command available?
   - is front-end src folder a git repository?
   - git commit
   - git push

# Thoughts for vNext

* [ ] Split loading of libraries (moon, etc) to limit the number of paths added to ExpressJS - allowing for lower overheads when using different libraries for different endpoints.
* [ ] Apply Babel to uibuilderfe.js to allow it to use ES6 with backward compatibility.

  Note the current need for an `endsWith()` polyfill for IE11.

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

* [x] Add example flows to the Node-RED library. Started, 2 already added.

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

- Enable tilib.findPackage to deal with meta-packages. e.g. @syncfusion/ej2-vue-schedule - This does not install a package called "ej2-vue-schedule" but in fact installs 17 other packages! [Issue #69](https://github.com/TotallyInformation/node-red-contrib-uibuilder/issues/69). The workaround for this is to use a build step so this is the bottom of the pile unless someone wants to do a PR. Any "fix" would likely require a lot of code for very little, if any, reward.
