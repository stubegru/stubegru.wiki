**Notification System**
Interface for triggering notifications from PHP backend scripts. Notifications can be displayed in the menubar or sent to the user via mail.

**Usage**
```` php
require_once "$BASE_PATH/modules/notifications/notification_system.php";
newNotification($trigger, $triggerId, $triggerInfoHeadline, $triggerInfoText, $triggerExtraInfo, $userId, $action);
newNotification($constants["report"],0,"Headline","<h1>Content</h1>","Technischer Bug",$loggedInUserId,$constants["info"]);
````