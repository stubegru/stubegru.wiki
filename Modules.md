Every Module consists of HTML, PHP, JS and CSS for it's unique functionality.
A module should be designed to be included in [any view](Views) and should always have the same function.

## module.json

Every module is saved in a seperate folder in `modules` folder and has at least a `module.json` file:

```` json
{
    "type": "stubegruModule",
    "name": "wiki/favorites",
    "description": "Add wiki articles to your favorites",
    "author": "Some cool person",
    "url": "link to project page",
    "license": "MIT",
    "dependencies" : {
        "blocking" : ["menubar"],
        "nonBlocking" : [],
        "backend": ["wiki/utils"]
    },
    "html": [ "module.html" ],
    "js": [ "favorites.js" ],
    "css": [ "favorites.css" ],
    "cronjob" : [ "cronjobs/clean_calendar.php" ]
}
````
Html files listed in the `html` property are automatically loaded and appended to the module's html Element [in the view](Views).
Js files listed in the `js` property are automatically loaded **and executed**.
Css files listed in the `css` property are automatically loaded and added to the page.

### Cronjobs
In the `cronjob` array some backend scripts can be defined that are automatically called every time stubegru's cronjob handler (modules/cronjob/cronjob.php) is triggered.

You can also add custom cronjobs in the `custom/config.json` file:
```js
{
    //Cronjobs triggered by stubegru's cronjobhandler additionally to the cronjobs registered by the modules
    "cronjob": [
        "special_script_to_run_every_day.php" //Relative to custom/ path
    ]
}
```

## Order of loading modules | Dependencies
Stubegru has an algorithm to load each module ([included in a view](Views)) at the right time.
In the `module.json` blocking and non-blocking dependencies of a module can be specified.

````json
    "dependencies" : {
        "blocking" : ["menubar"],
        "nonBlocking" : ["user_management"],
        "backend": ["wiki/utils"]
    },
````

The module loader makes sure that:
- all **blocking modules** are **fully loaded before the current module** is set to load.
- all **nonBlocking modules** are **present in the [current view](Views-and-Modules)**. No matter wether they are allready loaded or not.
- all **backend modules** are **present in the `modules` folder**. No mater wether they are included in the current view.
- there is **no circle of dependencies** between **blocking modules**.

### Best practice: Extra libraries as dependencies of modules
If a module needs external libraries or scripts, they should be included in the modules folder: `modules/MODULE_NAME/libs/LIBRARY_NAME/`
Theese LIBRARY_NAME-subfolders should be own modules ( with a `module.json`) and should be added as dependencies of the MODULE_NAME-module.