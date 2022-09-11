Some modules require configurations or templates that have to be adapted differently for each institution or for each installation. For this purpose, there is a folder named `custom` in the project root. If this folder is not allready there, you can just create it.

Here various files can be created to individualize the installation:

## Custom views

There is the possibility for [each view](https://github.com/stubegru/stubegru/wiki/Views) (see folder `views`) to create a modified variant. The best way to do this is to copy the original view and place the copy at `custom/views` (create folder if not allready done). Here you can change [modules](https://github.com/stubegru/stubegru/wiki/Modules) or static information as HTML code. If there is a modified view in the `custom/views` folder, stubegru always loads this modified view and ignores the default view.

## Templates

For some modules it is possible or necessary to create specific templates in the `custom` folder:
- [Monitoring Template](https://github.com/stubegru/stubegru/wiki/Monitoring-Module)
- [Evaluation Templates](https://github.com/stubegru/stubegru/wiki/Evaluation-Module)

## config.json

In the `config.json` file further specific settings can be made. 
> **Note:** All server specific settings should be set in the `.htaccess` file.

```javascript
{
    //Cronjobs triggered by stubegru's cronjobhandler additionally to the cronjobs registered by the modules
    "cronjob": [
        "special_script_to_run_every_day.php" //Relative to custom/ path
    ],

    //Assignment of the standard mail templates to the contact channels. If a room is selected, the mail template with the TemplateId assigned here is selected by default.
    "roomTemplateAssignment": {
        "personally": 1,
        "phone": 2,
        "webmeeting": 3
    }
}
```