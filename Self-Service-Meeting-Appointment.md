The module for self-service meeting appointment can be found at: `ts_modules/calendar/frontend_self_service`. It implements another frontend for meeting appointment by unregistered users (without account).   
This module makes use of the module for handling **spam filters** for meeting appointments: `ts_modules/spam_filter`

# Configuration

## Permission Requests

* **CALENDAR_SELF_SERVICE** is set to `anybody` by default   
 => even unregistered users can use this module. Dont define this permissionRequest to disable self-service module.
* **SPAM_FILTER_READ**
* **SPAM_FILTER_WRITE**

## Config values
> Config values are set in `custom/config.json`

```js
    "selfServiceMaxMeetingsByIp": 2,
    "selfServiceMaxMeetingsByIpSeconds": 10,
    "selfServiceMaxMeetingsByIpExpireDays": 14,
    "selfServiceMaxMeetingsByMail": 2,
    "selfServiceMaxMeetingsByMailDays": 7,
    "selfServiceMaxMeetingsByMailExpireDays": 7,
    "selfServiceKeepLogDays": 10
```

## Custom texts
There are some info texts for users that are handled as mail-templates (html). If there's a custom variant at `custom/mail_tempplates` it is used. Otherwise the default template from `mail_templates` is used:

* self_service_privacy_text.html
* self_service_info_text.html

## SQL tables

* **self_service_log** (id,ip,name,mail,created)
* **spam_filter** (id, name, type, ip, mail, reason, created, expires, creator)

## Cronjobs

* spam_filter/cronjob/delete_old_log_entries.php
* spam_filter/cronjob/delete_expired_spam_filter.php
