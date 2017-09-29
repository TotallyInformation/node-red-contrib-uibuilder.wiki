Just a quick note to say that, if you want to add a uibuilder app to your mobile's home screen, you need a manifest.json file.

There is a default `manifest.json` provided that should just automatically work. However, we have some reports that, if you change the URL to something other than `uibuilder`, it may not work correctly. If this happens, please copy the template version from the uibuilder node to your local src folder - something like `~/.node-red/uibuilder/<urlname>/src`.

If you want a full experience when adding to your home screen, you will also need to add some icon's and change the html file to include them.