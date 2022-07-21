Stubegru has an algorithm to load each module ([included in a view](Views-and-Modules)) at the right time.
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