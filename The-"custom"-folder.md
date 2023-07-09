Some modules require configurations or templates that have to be adapted differently for each institution or for each installation. For this purpose, there is a folder named `custom` in the project root. If this folder is not allready there, you can just create it.

Here various files can be created to individualize the installation:

## Custom views

There is the possibility for [each view](https://github.com/stubegru/stubegru/wiki/Views) (see folder `views`) to create a modified variant. The best way to do this is to copy the original view and place the copy at `custom/views` (create folder if not allready done). Here you can change [modules](https://github.com/stubegru/stubegru/wiki/Modules) or static information as HTML code. If there is a modified view in the `custom/views` folder, stubegru always loads this modified view and ignores the default view.

## Templates

For some modules it is possible or necessary to create specific templates in the `custom` folder:
- [Monitoring Template](https://github.com/stubegru/stubegru/wiki/Monitoring-Module)
- [Evaluation Templates](https://github.com/stubegru/stubegru/wiki/Evaluation-Module)

### Mailtemplates
Default stubegru mailtemplates will be serverd from `.html` files in the corresponding module's folder. If a mailtemplate can be overwritten/configured per institution, this should allways be done by an entry in the `custom/config.json`


## Config files
There are three different configuration files.

1. **.htaccess** This file is not located in the custom folder, but in the projectroot directory. Here all server specific values are configured. All sensitive data like passwords or API keys should be configured in this file. More info: [Wiki article about htaccess](https://github.com/stubegru/stubegru/wiki/htaccess)

2. **custom/config.json** This file contains all customizations of the software for an installation or an institution.

3. **custom/custom_event_config.js** In this file user defined functions can be defined.


## The config.json file

In the `config.json` file further specific settings can be made. 
> **Note:** The content of this file and all values are public accessable. All sensitiv or server specific settings should be set in the `.htaccess` file.

There are some basic values that should be set in the config.json file. A lot of other settings can be done in this file. Read the corresponding module's wiki page to see the possible values.

```javascript
{
    "applicationName": "Stubegru Test",
    "institutionMailAddress": "stubegru@example.com",
    "institutionName": "Stubegru Company",
    "institutionMailPostfix": "Company Name<br>Company Address",
    "adminMail": "admin@example.com",
    "evaluationSurveyId": "1",
    "favicon": "/assets/images/favicon.png",  
}  
```

### Read a value from config.json in source code
When reading a value from config.json in any script, make sure to test if this value was set. If unset, provide a default value or error handling.

**PHP**
```php
$INCLUDED_IN_SCRIPT = true;
require_once "$BASE_PATH/utils/constants.php";

$someValue = isset($constants["CUSTOM_CONFIG"]["valueId"]) ? $constants["CUSTOM_CONFIG"]["valueId"] : "defaultValue";
```

**Javascript**
```js
const configvalue = stubegru.constants.CUSTOM_CONFIG.valueId || "defaultValue"
```


## The custom_event_config.js

Modules can trigger event hooks via this file. The custom_events module reads that configuration file and react ot the triggered events. Note that the `trigger` function returns a **Promise**.

Trigger an event in javascript code:
```js
await stubegru.modules.customEvents.trigger("eventId",data);
```

Example configuration of a custom event:
```js
const customEventConfig={
    generateMeetingTitle: {
        description: "When the 'New Meeting' form is initializes, this function is called to generate a default title for the meeting. Should return a string with the meeting title",
        event: function () {
            return "Beratungstermin";
        }
    }
}
```