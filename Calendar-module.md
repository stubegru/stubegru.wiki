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