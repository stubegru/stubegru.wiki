Stubegru provides a two layered authorization system. Scripts or elements can request specific permissions, called **permissionRequests**. Every user has specific permission levels, called **permissions**. The assignment of permissionRequests to permissions in the table `permission_requests` describes **which permissions a user needs to fulfill a permissionRequest**.

# Configure Permissions

## Permissions
New permissions can be created directly in the database in the table `permissions`. There is no interface in the frontend for creating or deleting permissions.  
To configure which user accounts are assigned which permissions use stubegrus user management. There are generated toggles for each permission, defined in the table `permissions` automatically.

## Permission Requests
PermissionRequests are requested by backend scripts or used to display certain HTML elements for certain users. A permissionRequest consists only of its name and can be hardcoded in the corresponding script. The assignment, which permissions a user needs to fulfill such a permissionRequest, is created in the table `permission_requests`. There, at least one entry with an assigned permission should be created for each permissionRequest used.

> ⚠️ If an entry for a requested permissionRequest is missing in the table, it is rejected for each user and access to the corresponding resource is denied.

If multiple permissions are required to fulfill a permissionRequest, multiple rows with the same permissionRequest can be created in the `permission_requests` table. A user must then fulfill **all** of these permissions in order to fulfill the permissionRequest.

## Default Values
If you run the script `demo_init.sql` during the installation, some default permissions and permissionRequests will be created automatically.


# Use permissons in your module

## Backend

### Manually in PHP
To execute a function or script only if the currently logged in person has a certain permission, the function `permission_required($permission)` included via `connect.php` is used. If the logged in Person has the permission, the script will continue to run normally. If not, the execution will be aborted and the following data will be returned:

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
Nevertheless, permissions can also be checked in the frontend. The **asynchronous** function `stubegru.modules.userUtils.getUserInfo(userId)` can be used for this purpose. The return object contains the `permissions` property, which contains a list of all permissions for this user:

```json
{
   "permissions":[
      {
         "id":"delete",
         "description":"permission to delete records"
      },
      {
         "id":"user_management",
         "description":"modify user data"
      }
   ]
}
```


### View access
Access for displaying a view can be configured via [**stubegruAttributes**](https://github.com/ZSB-HSB/studiservice-hsb/issues/4) in the according view.

````html
<!-- Access for anybody (no login required) -->
<stubegruAttribute hidden data-name="access" data-value="anybody"></stubegruAttribute>

<!-- Access for any logged in user (no permission required) -->
<stubegruAttribute hidden data-name="access" data-value="user"></stubegruAttribute>

<!-- Access for any user with permission "admin" -->
<stubegruAttribute hidden data-name="access" data-value="admin"></stubegruAttribute>
````


### Show / Hide Elements

To show elements for users with certain permissions, the CSS classes can be used according to the following scheme: `.permission-PERMISSION_ID .permission-required`.    
The PERMISSION_ID must be replaced with the id of the corresponding permission. The class `.permission-required` should always be used additionally to initially hide these elements when loading the page.  

```html
<button class="permission-calendar_owner permission-required">
    Create calendar meeting 
</button>
```

After loading all modules the asynchronous function `stubegru.modules.userUtils.updateAdminElements()` is called automatically. If elements are reloaded asynchronously, the function should be called again manually after the elements are fully loaded.

### Default permissions per user group

Default user groups (admin,hiwi,berater...) are defined in the table `Rollen`. In this table there should exist a column for each permission called `permission_<permission_id>`. Setting this value to 1 for a specific user group (rows of this table) means that this user group has this permission by default when creating a new user of this user group. Later on permissions can be changed per user independent of it's user group.