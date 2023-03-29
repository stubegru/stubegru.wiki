# Summary
The new Monitoring module uses the [survey module](Survey-Module) for handling the survey logic. The monitoring module itself only cares about generating html containers and controls for the survey module. Finally the monitoring javascript initialises the survey module via it's javascript interface.

# Step by Step

### monitoring.js

```javascript
//Load Survey template
const monitoringTemplatePath = $(`stubegruModule[data-name="monitoring"]`).attr("data-template-path");
stubegru.modules.survey.initSurvey(monitoringTemplatePath, "#monitoringContainerEvaluation", "");

//Register sumbit button
$("#monitoringSubmitEvaluationButton").on("click",()=>stubegru.modules.survey.submitSurvey(monitoringTemplatePath));
```

### module.json
Add modules as blocking dependencies.
```json
    "dependencies": {
        "blocking": [
            "menubar",
            "alerts",
            "user_utils",
            "survey"
        ],
        "nonBlocking": [],
        "backend": []
    }
```
    
### module.html

```html
<!--add html container and buttons-->
<div id="monitoringContainerEvaluation">

</div>
<div class="row">
    <div class="col-md-12">
        <button type="button" class="btn btn-primary pull-right" id="monitoringSubmitEvaluationButton">Speichern und
            Fertig</button>
        <button type="button" class="btn btn-default pull-right" style="margin-right: 10px;" hidden>Speichern und
            Weiter</button>
    </div>
</div>
```
                    
### Views
```html
<!-- Add to views -->
<stubegruModule data-name="survey"></stubegruModule>
<stubegruModule data-name="monitoring" data-template-path="custom/monitoring_template.html"></stubegruModule>
 ```

# Permission Requests

When using the monitoring module you need to set the permissionRequests: `MONITORING_READ` (to see download CSV Button in the second level menu) and `MONITORING_WRITE` (to see the Monitoring button in the top level menu)