Module to give feedback to the user about the result of any operations. Can display alerts and toasts. `sweetalert` is used to display alerts, toasts are implemented via bootstrap alerts.

**Usage:**
```javascript
stubegru.modules.alerts.alert({
                title: "Title"
                text: "Text",
                type: "success|info|warning|error",
                mode: "toast|alert"
            });
``` 
If the `mode` is not set, an **alert** is automatically shown for `warning` and `error`, an **toast** is shown for all other `types`.