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