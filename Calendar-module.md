# Calendar Module
The calendar module is one of the most comprehensive stubegru modules and implements various workflows of the meeting assignment. Meetings can be created and assigned to customers. The module also includes the management of consulting rooms and mail templates, which are sent automatically when an appointment is assigned. Also the marking of mail addresses for the [feedback questionnaire](https://github.com/stubegru/stubegru/wiki/Survey-Module) is implemented by this module.

## Two frontends
The special thing about this module is that there are two different frontends to interact with meetings. Both frontends use the same backend.

### frontend_classic
In this frontend, creating a meeting and assigning it to a client happens in one step. Internally, the backend scripts for creating and assigning meetings are called one after the other.   
To use this frontend the module must be included in the corresponding [view](https://github.com/stubegru/stubegru/wiki/Views) as follows

```html
<stubegruModule data-name="calendar/fullcalendar"></stubegruModule>
<stubegruModule data-name="calendar/frontend_classic"></stubegruModule>
```

### frontend_two_stage
In this frontend, meetings are first created by advisors. In a second separate step, these meetings are assigned to clients by assistants. The assignment of a meeting can also be cancelled.   
To use this frontend the module must be integrated in the corresponding [view](https://github.com/stubegru/stubegru/wiki/Views) as follows

```html
<stubegruModule data-name="calendar/fullcalendar"></stubegruModule>
<stubegruModule data-name="calendar/frontend_two_stage"></stubegruModule>
```

## Config Values
The following [config values](https://github.com/stubegru/stubegru/wiki/The-%22custom%22-folder#configjson) can be used to customize the text snippets used for mail generation:

| **config key**                  | **datatype** | **description**                                                                                                                                    | **default**                                                          |
|---------------------------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| assignMeetingAdvisorMailText    | string       | **Body** of the mail sent to the assigned **advisor** when **assigned** a meeting. Html and Template Variables supported.                          | `assign_meeting_advisor_mail_template.html`                          |
| assignMeetingAdvisorMailSubject | string       | **Subject** of the mail sent to the assigned **advisor** when **assigned** a meeting. Html and Template Variables supported.                       | "$INSTITUTION_NAME Termin vergeben am " . $meetingData["datePretty"] |
| cancelMeetingAdvisorMailText    | string       | **Body** of the mail sent to the assigned **advisor** when **canceled** a meeting. Html and Template Variables supported.                          | `cancel_meeting_advisor_mail_template.html`                          |
| cancelMeetingAdvisorMailSubject | string       | **Subject** of the mail sent to the assigned **advisor** when **canceled** a meeting. Html and Template Variables supported.                       | "$INSTITUTION_NAME Termin abgesagt am " . $meetingData["datePretty"] |
| cancelMeetingClientMailText     | string       | **Body** of the mail sent to the assigned **clinet** when **canceled** a meeting. Html and Template Variables supported.                           | `cancel_meeting_client_mail_template.html`                           |
| cancelMeetingClientMailSubject  | string       | **Subject** of the mail sent to the assigned **client** when **canceled** a meeting. Html and Template Variables supported.                        | "$INSTITUTION_NAME Termin abgesagt am " . $meetingData["datePretty"] |
| icsDescriptionTemplate          | string       | Value of the filed **description** in the ics attachment. Plain text only, but Template Variables supported                                        | ""                                                                   |
| censorMeetingClientData         | boolean      | Wether client's personal data (issue,mail,phone) is displayed for every user or only for the assigned advisor                                      | **true**                                                             |
| roomTemplateAssignment          | object       | Object to connect room types (by room's channel) with corresponding mail templates. Selecting a room automatically selects a fitting mali template | **undefined**                                                        |

#### Example for `roomTemplateAssignment`:
```json
{    "personally": 1,        "phone": 2,        "webmeeting": 3    }
```
> this means when selecting a room with channel **personally**, the mailtemplate with id **1** is auto-selected in the mailtemplate dropdown

## Custom Events
The following custom-events can be configured to modify this module's behaviour:

```js
"generateMeetingTitle" : {
        "description": "When the 'New Meeting' form is initializes, this function is called to generate a default title for the meeting. Should return a string with the meeting title",
        "event" : function () {
            return "Beratungstermin";
        }
    }
```


## Channel attributes

There are three places where a channel attribute is relevant:

- Rooms
    - Table: `Raeume`
    - column: `kanal`
    - Template Variable: `{Raum_Kanal}`
    - Values: `personally`, `webmeeting`, `phone`.
    - Usage: type of a room, used in frontend_classic to assign default mailtemplates to rooms
- Meeting
    - Table: `Termine`
    - column: `channel`
    - ~template variable~
    - Values: `personally`, `webmeeting`, `phone`, `all`, `digital`.
    - Usage: Used in frontend_two_stage to allow a consultant to pre-select which dates this appointment could be offered via. The actual selection of the channel takes place in the second step when the appointment is assigned.
- Clients
    - Table: `Beratene`
    - column: `channel`
    - Template variable: `{Klient_Kanal}` *earlier {Termin_Kanal}*
    - Values: `personally`, `webmeeting`, `phone`, `unknown`. 
    - Usage: Determined by customers when making appointments in frontend_two_stage, according to the possible selection by `meeting.channel`. In frontend_classic this selection does not exist, no value is passed. The script `create_meeting_assignment.php` automatically sets the value to **unknown** in this case. The value for the template variable **{Klient_Kanal}** is translated into a human readable text with the following function:

```php
function prettyChannelName($channel)
{
    $channelDescriptions = array(
        "personally" => "Persönliches Gespräch",
        "phone" => "Telefonberatung",
        "webmeeting" => "Webmeeting",
        "unknown" => "unknown"
    );
    return $channelDescriptions[$channel];
}
```

## Meeting Blocks
<img width="3086" height="2183" alt="image" src="https://github.com/user-attachments/assets/15e57e41-9ec6-42ec-949b-0a9abe258369" />

