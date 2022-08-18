Stubegru supports an extensive authorization system. New permissions or permission levels can be created directly in the database in the table `Rechte (id, description)`. There is no interface in the frontend for this (yet).   
Admins can configure which user accounts are assigned which permissions via the user management.

## Default Permissions
Stubegru uses some default permissions to handle access to some content/workflows. Depending on which modules are used in your installation, some or all of these default permissions should be created. If you run the script `demo_init.sql` during the installation, the default permissions will be created automatically.

The following default permissions are used by Stubegru

| Id           | Description                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------|
| admin        | Administrative Aufgaben: Nutzerverwaltung, Quicklinks editieren                                           |
| beratung     | Beratungsaufgaben: Beratungstermine anlegen, Monitorin/Evaluation Download, Tagesaktuelle Infos bearbeite |
| monitoring   | Berechtigung um das Monitoring zu benutzen                                                                |
| wiki_autor   | Erlaubnis um Wiki Artikel zu bearbeiten, zu erstellen und zu löschen.                                     |
| telefonnotiz | Jede Person mit dieser Berechtigung wird in der Liste der Empfänger für Telefonnotizen angezeigt          |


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