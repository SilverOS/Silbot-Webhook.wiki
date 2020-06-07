<a href="https://github.com/SilverOS/Silbot-Webhook/blob/889926a7fe0c573f534d8ebe1bf1d9f4bb989150/functions/objects.php#L469">(Every main media object)->send()</a> is made to resend a media to another place, it usually has these properties:

```php
function send($chat, ... ,$botObject = false) {
```
* `$chat`: Is always the first variable and the only required
* `...`: are the normal arguments to the send.. Method, excluding information already stored in the file class (like file_id,duration etc.)
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`
For example, for audio files:
```php
//NORMAL botAPI method:
function sendAudio($chat, $audio, $caption = '', $keyboard = false, $keyboard_type = false, $duration = false, $performer = false, $title = false, $thumb = false, $parse_mode = false, $reply_to_message_id = false, $disable_notification = 0) {
//audio class save() method:
function send($chat, $caption = '', $keyboard = false, $keyboard_type = false,$thumb=false, $parse_mode = false, $reply_to_message_id = false, $disable_notification = 0,$botObject = false) {
// As you can see, $audio, $duration, $performer,$title arguments are automatically inserted

```