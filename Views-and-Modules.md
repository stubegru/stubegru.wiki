The entire application is structured in views and modules.

### VIEWS
A view can be thought of as a single page that contains various modules and functions.    
All views are stored in the folder `views` and are basically html files.   
 To call a specific view in the browser the GET parameter `view` is used:

```
https://localhost/stubegru/?view=wiki_show_article&artikel=2
```

#### Inlcude Modules
The special thing about that view files is that stubegru modules can be included:

````html
<stubegruModule data-name="MODULE_NAME"></stubegruModule>
````

The modules are **not** loaded in the order in which they are included. The order is optimized by [the module scheduler](Module-dependencies).   

#### Set attributes
You can also use `<stubegruAttributes>` in the view files to declare some view specific attributes such as the page's title:
````html
<!-- Set page's title -->
<stubegruAttribute hidden data-name="title" data-value="Dashboard"></stubegruAttribute>

<!-- Set view access, see https://github.com/ZSB-HSB/studiservice-hsb/issues/60 -->
<stubegruAttribute hidden data-name="access" data-value="user"></stubegruAttribute>

<!-- Set favicon (png, path relative to BASE_URL starting with '/') -->
<stubegruAttribute hidden data-name="favicon" data-value="/path/to/favicon.png"></stubegruAttribute>
````
<br><br>
### MODULES
Every Module consists of HTML, PHP, JS and CSS for it's unique functionality.
A module should be able to be included in any view and should always have the same function.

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
Html files listed in the `html` property are automatically loaded and appended to the module's html Element in the view.
Js files listed in the `js` property are automatically loaded and executed.
Css files listed in the `css` property are automatically loaded and added to the page.

#### Order of loading modules | Dependencies
As mentioned above the order of loading modules and it's dependencies is optimized by [the module scheduler](Module-dependencies)

#### Extra libraries as dependencies of modules
If a module needs external libraries or scripts, they should be included in the modules folder: `modules/MODULE_NAME/libs/LIBRARY_NAME/`
Theese LIBRARY_NAME-subfolders should be own modules ( with a `module.json`) and should be added as dependencies of the MODULE_NAME-module.