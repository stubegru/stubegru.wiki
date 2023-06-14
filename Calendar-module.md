# Calendar Module
Das Kalendar Modul ist eins der umfangreichsten stubegru Module und implementiert verscheiden Workflows der Terminvergabe. Termine können erstellt und an Kunden vergeben werden. Das Modul umfasst ebenfalls die Verwaltung der Beratungsräume und Mailtemplates, die im Falle einer Terminvergabe automatisiert versendet werden. Auch das vormerken von Mailadressen für den [Feedbackfragebogen](https://github.com/stubegru/stubegru/wiki/Survey-Module) wird durch dieses Modul umgesetzt.

## Zwei Frontends
Das besondere an diesem Modul ist, dass es zwei verschiedene Frontends gibt um mit Terminen zu interagieren. Beide Frontends verwenden das gleiche backend.

### frontend_classic
In diesem Frontend passiert das Erstellen eines Termins und das Vergeben an einen Kunden in einem Schritt. Intern werden dafür nacheinander die Backend Scripte zum Termin erstelln und vergeben aufgerufen.   
Um dieses Frontend zu bentuzen muss das Modul folgendermaßen im entsprechenden [view](https://github.com/stubegru/stubegru/wiki/Views) eingebunden werden

```html
<stubegruModule data-name="calendar/fullcalendar"></stubegruModule>
<stubegruModule data-name="calendar/frontend_classic"></stubegruModule>
```

### frontend_two_stage
In diesem Frontend werden Termine zunächst von Beratenden erstellt. In einem zweiten gesonderten Schritt werden diese Termine durch Hilfskräfte an die Kunden vergeben. Die Vergabe eines Termins kann auch wieder rückgängig gemacht werden.   
Um dieses Frontend zu bentuzen muss das Modul folgendermaßen im entsprechenden [view](https://github.com/stubegru/stubegru/wiki/Views) eingebunden werden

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