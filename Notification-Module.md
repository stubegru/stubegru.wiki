The notification module provides an interface for triggering notifications from PHP backend scripts. Notifications can be displayed in the menubar as online notification or sent to the user via mail.

## Emitters and types
The notification module works with **notification emitters** and **notification types**.

### Emitter
A notification emitter represents an **input channel** through which notifications can be created. Each script that creates a notification specifies an emitter type. This emitter type is hardcoded in the corresponding script and is the same in every stubegru installation.

### Type
A notification type represents an **output channel** for notifications. Each stubegru installation can use different notification types. Each user can choose which notification types to subscribe to and whether to be notified online or by mail. The different notification types can be edited in the table `notification_types`. The `demo_init.sql` script already creates the usual notification types in this table.

### Linking emitter and types
Additionally you have to configure which **emitters** send to which **types**. This is done via the mappings in the `notification_emitter` table. The `demo_init.sql` script already creates the usual mappings in this table.
> ⚠️ For each emitter used in any script, there should be an entry in this table. If no type is assigned to an emitter, the notification will **not be sent at all**.   

To assign multiple types to an emitter, you can simply create multiple rows in the table with the same emitter.

### Linking users and types
Which user subscribes to which notification type can be set directly in the Stubegru software via the frontend. In the secondary menu there is the menu item "Benachrichtigungen konfigurieren".

Notification subscriptions can also be set directly in the database. The table `notification_type_user` is relevant for this. Here a user (via its id) is linked to a notification **type** (not emitter). In the columns `mail` and `online` the corresponding notification type can be subscribed (set to 1) or canceled (set to 0). If the specific row for a user and a notification type is missing, this is evaluated as if the user had unsubscribed this notification.

### Roles
Predefined roles can be created using the `roles` and `role_presets` tables. Each user account is assigned to a role. When a new user account is created, the notification subscriptions are set according to the configured role values. Each user can configure his notification subscriptions individually afterwards.


## Usage
Send a notification from a backend script
```` php
require_once "$BASE_PATH/modules/notifications/notification_system.php";
$notificationText = "This is your new notification content";
newNotification("DAILY_NEWS", $newsId, "Your cool title", $notificationText, $own_id, "UPDATE");
````

Definition of the `newNotification` function:
````php
/**
 * Create a new global notification and deliver to all subscribers via mail or online notification
 * @param $emitterChannel Channel this notification is emitted to. Relations in `notification_emitter` table assign notification types to each channel
 * @param $emitterId Id of the object emitting this notification
 * @param $action CREATE|UPDATE|DELETE|INFO
 * @param $title title of the notification
 * @param $text content of the notification. HTML may be used here
 * @param $userId the user that triggered this notification
 */
function newNotification($emitterChannel, $emitterId, $title, $text, $userId, $action)
````