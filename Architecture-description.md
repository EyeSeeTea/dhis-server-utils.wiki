
### The main folders for the project:
* [Core](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/core): [dhis2Api.js](https://github.com/EyeSeeTea/dhis-server-utils/blob/development/core/dhis2Api.js) that contains all the REST requests and the server URL.

* [directives](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/directives): Contains some components, like the [menu](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/directives/menu), the [header](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/directives/header), a [messagesController](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/directives/messages) to show formatted messages(info, success, warning, danger), the [progressbar](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/directives/progressBar).
* include: contains the jangular, boostrap  and jquery libraries.

* [modules](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/modules): This folder contains all the new modules. The structure of that is, a folder with the name, and the html file and the js controller. For example: [compScore module](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/modules/compScore). 

* [language](https://github.com/EyeSeeTea/dhis-server-utils/tree/development/languages): This folder contains the language files, like en.json.

[manifest.webapp](https://github.com/EyeSeeTea/dhis-server-utils/blob/e0e921be1f6acae01ada96cedf0bcb86df1f895d/manifest.webapp) This is a configuration file of the webapp, contains icon, name, server url...


###  Create a new Module:

 A new module needs be included in: [app.js](https://github.com/EyeSeeTea/dhis-server-utils/blob/e0e921be1f6acae01ada96cedf0bcb86df1f895d/app.js)

 Example of module:
* [js controller](https://github.com/EyeSeeTea/dhis-server-utils/blob/e0e921be1f6acae01ada96cedf0bcb86df1f895d/modules/compScore/compScoreController.js)
* [html view](https://github.com/EyeSeeTea/dhis-server-utils/blob/e0e921be1f6acae01ada96cedf0bcb86df1f895d/modules/compScore/compScoreView.html)

 Important, you remember to include the dhis2api calls in this [line](https://github.com/EyeSeeTea/dhis-server-utils/blob/e0e921be1f6acae01ada96cedf0bcb86df1f895d/modules/compScore/compScoreController.js#L19)

