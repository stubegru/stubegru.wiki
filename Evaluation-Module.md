The Evaluation Module works similar to the [Monitoring Module](https://github.com/stubegru/stubegru/wiki/Monitoring-Module) and uses the interfaces of the [Survey Module](https://github.com/stubegru/stubegru/wiki/Survey-Module).

## Custom files

### Evaluation template file
- Create the questions and evaluation template file [as described for the survey module](https://github.com/stubegru/stubegru/wiki/Survey-Module#survey-template-syntax)
- By default save this template file at `custom/evaluation_template.html`
- If you need to use another path, create a custom view and set the reference to your custom evaluation template file using the `data-template-path` attribute:

```html
<stubegruModule data-name="evaluation" data-template-path="custom/evaluation_template.html"></stubegruModule>
```

### Evaluation mail template

When evaluation mails are sent by [`send_feedback_mails.php`](https://github.com/stubegru/stubegru/blob/main/modules/evaluation/send_feedback_mails.php) a default mail template (defined directly in the php file) is used. If you want to use a custom mail template create a file at `custom/evaluation_mail_text.html`

You should use the placeholder `{{evaluationLink}}` in your custom mail template, since this is replaced by the unique evaluation link when sending the mail.

## Permission Requests

When using the evaluation module you need to set the permissionRequests: `EVALUATION_READ` (to see download CSV Button in menu) and `EVALUATION_WRITE`


