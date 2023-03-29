# Summary
Module for creating survey like questionnaires. Can not be used as standalone module, since it must be used with another "parent module" caring about the questionnaire container and the controls (Submit button, reset button...)

For an **example usage** see the [monitoring module](Monitoring-Module)

# Usage
## Question Syntax in Database

### Example
Add the follwing values in the survey_questions table in Database:   

![db_screenshot](https://user-images.githubusercontent.com/16277477/176201221-9db2cd91-a165-4ba8-a6ac-b2e069dadebd.png)

   
This generates a free text input used in survey with id 1 and executes an action if anything changes in this input:
![ui_screenshot](https://user-images.githubusercontent.com/16277477/176201255-3718841b-3d7d-4913-bdb4-80953a37df2f.png)

   
Generated Html:
```html
<question data-question-id="1" class="personal-info">
    <div class="form-group">
        <label>Vorname</label>
        <p class="help-block">Bitte geben Sie hier Ihren Vornamen ein</p>
        <input type="text" class="form-control" id="question-1-1">
    </div>
</question>
```

### Input Types
| **Input Type** | **Description**                            | **Action triggers on**     | **Answer Options**           |
|----------------|--------------------------------------------|----------------------------|------------------------------|
| input:text     | Free text input                            | value changes              | [optional] auto suggest list |
| input:number   | Number input                               | value changes              | [optional] auto suggest list |
| input:*        | * input (see html input types)             | value changes              | [optional] auto suggest list |
| text           | Textarea for multiline text input          | value changes              | -                            |
| select         | Dropdown select                            | value changes              | select options ℹ️             |
| radio          | Radiobuttons (single select)               | value changes              | radio options ℹ️              |
| radio-inline   | same as `radio` but multiple items per row | value changes              | radio options   ℹ️            |
| checkbox       | Checkboxes (multi select)                  | value changes              | checkbox options  ℹ️          |
| toggle         | Toggle (single checkbox)                   | **toggle is clicked**      | -                            |
| rating         | Rating with five gradations (radios)       | **any option is selected** | -                            |

> ℹ️  **select:** option action triggers on selecting this option, option's text property is rendered as the option's title attribute

> ℹ️  **radio and radio-inline:** option action triggers on selecting this option, option's text property is rendered as tooltip

> ℹ️ **checkbox:** option action triggers on selecting and deselectiong this option, option's text property is rendered as tooltip

## Action Syntax
```txt
ACTION = TYPE":"SELECTOR["|"ACTION]
TYPE = "show" | "hide" | "toggle"
SELECTOR = question-group | CSS-CLASS

Example: show:personal-info, hide:surname|show:firstname
```

## Survey Template syntax
```html
<survey data-survey-id="1">
    <question data-question-id="4">
        <!--The input is generated here-->
    </question>
    <!--Some styling or static text may be added anywhere-->
    <question data-question-id="15" class="survey-hidden">
        <!--Hidden question (can be shown by action)-->
    </question>
</survey>
```

# Authorization

When creating a survey in the `survey_survey` table you have to set two auth options: `auth` and `adminAuth`. Use [**permissionReqeusts**](https://github.com/stubegru/stubegru/wiki/Permission-System#permission-requests) as values here.
* **`auth`** defines the permissionRequest that is necessary to **submit data** (answer the survey)
* **`adminAuth`** defines the permissionRequest that is necessary to **download all answers** as csv file

# Dataflow Diagrams
![Dataflow Survey Module init](https://user-images.githubusercontent.com/16277477/176201333-1fa7de40-81c5-4193-aa4f-3acbfe3a5828.png)
![Dataflow Survey Module submit](https://user-images.githubusercontent.com/16277477/176201317-9d44412e-1789-406a-8538-86fad6f54274.png)


