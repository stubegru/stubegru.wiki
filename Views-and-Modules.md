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
