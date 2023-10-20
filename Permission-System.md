Stubegru provides a two layered authorization system. Scripts or elements can request specific permissions, called **permissionRequests**. Every user has specific permission levels, called **permissions**. The assignment of permissionRequests to permissions in the table `permission_requests` describes **which permissions a user needs to fulfill a permissionRequest**.

# Configure Permissions

## Permissions
New permissions can be created directly in the database in the table `permissions`. There is no interface in the frontend for creating or deleting permissions.  
To configure which user accounts are assigned which permissions use stubegrus user management. There are generated toggles for each permission, defined in the table `permissions` automatically.

### Reserved Keywords
The permissions `user` and `anybody` are built in permission levels and should never be used as permission ids for custom permissions.
- **anybody** - A request that requires the built in permission `anybody` is **granted in any case**. Even if the user is not logged in.
- **user** - A request that requires the built in permission `user` is **granted if the user is logged in**, regardless of any other permissions.

## Permission Requests
PermissionRequests are requested by backend scripts or used to display certain HTML elements for certain users. A permissionRequest consists only of its name and can be hardcoded in the corresponding script. The assignment, which permissions a user needs to fulfill such a permissionRequest, is created in the table `permission_requests`. There, at least one entry with an assigned permission should be created for each permissionRequest used.

> ⚠️ If an entry for a requested permissionRequest is missing in the table, it is rejected for each user and access to the corresponding resource is denied.

If multiple permissions are required to fulfill a permissionRequest, multiple rows with the same permissionRequest can be created in the `permission_requests` table. A user must then fulfill **all** of these permissions in order to fulfill the permissionRequest.

> ℹ️ The [permission keywords](#reserved-keywords) `anybody` or `user` can be used in the column `permissionId` to resolve a permissionRequest for any (any logged in) user. But theese **keywords can't be used as permissionRequest** directly.

## Default Values
If you run the script `demo_init.sql` during the installation, some default permissions and permissionRequests will be created automatically.

### Default permissions per user group

Predefined roles can be created using the roles and role_presets tables. Each user account is assigned to a role. When a new user account is created, the permissions are set according to the configured role values. The permissions for each user can be configured individually afterwards.


# Use permissons in your module

## Backend
### Manually in PHP
To execute a function or script only if the currently logged in person fullfills a certain permissionRequest, the function `permissionRequest($permReq)` included via `auth_and_database.php` is used. If the logged in Person fullfills all permissions required by this permissionRqeuest, the script will continue to run normally. If not, the execution will be aborted with a 401 status and will return something like this:

```json
{
    "status" : "error",
    "message" : "401 Unauthorized",
    "permission" : "$requiredPermission"
}
```

## Frontend
A secure permission check in the frontend is not really implementable, because all javascript checks could be bypassed by manipulating the code or calling it directly via the developer tools. So a **secure check** for the necessary permissions should **always happen in the backend**.

### Manually in Javascript
Nevertheless, permissions can also be checked in the frontend. When initializing the **user_utils** module, the property `stubegru.modules.userUtils.permissionRequests` will be set to an array containing all permissionRequests:

```json
[
    {
        "name": "ABSENCE_READ",
        "access": true
    },
    {
        "name": "ABSENCE_WRITE",
        "access": false
    }
]
```


### View access
Access for displaying a view can be configured by a `stubgegruAttribute` in the according view.
> ℹ️ Make sure to use permissionRequests here (**not** permissions and **not** the keywords `user` or `anybody`)   
> ⚠️ The view's (static) html template will **allways** be loaded from the server, even if the current user has **no access to view** the (dynamic) content of this view.

````html
<!-- Access for any user that fullfills permissionRequest "DEFAULT_VIEW_ACCESS" -->
<stubegruAttribute hidden data-name="access" data-value="DEFAULT_VIEW_ACCESS"></stubegruAttribute>
````

### Module access
Access for loading and displaying a module can be configured in the `stubgegruModule` tag in the according view.
> Make sure to use permissionRequests here (**not** permissions and **not** the keywords `user` or `anybody`)

````html
<!-- Access for any user that fullfills permissionRequest "MEETINGS_READ" -->
<stubegruModule data-name="calendar" data-access="MEETINGS_READ"></stubegruModule>
````


### Show / Hide Elements

To show elements for users with certain permissions, the CSS classes can be used according to the following scheme: `.permission-PERMISSION_REQUEST_NAME .permission-required`.    
The PERMISSION_REQUEST_NAME must be replaced with the name of the corresponding permissionRequest. The class `.permission-required` should always be used additionally to initially hide these elements when loading the page.  

```html
<button class="permission-ABSENCE_WRITE permission-required">
    Create new Absence 
</button>
```

After loading all modules the asynchronous function `stubegru.modules.userUtils.updateAdminElements()` is called automatically to hide/show theese elements. If elements are reloaded asynchronously, the function should be called again manually after the elements are fully loaded.