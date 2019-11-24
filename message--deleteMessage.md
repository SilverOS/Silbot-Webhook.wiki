<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L281">message->forwardMessage()</a> deletes the message using [deleteMessage](https://core.telegram.org/bots/api#deleteMessage).

```php
function deleteMessage ($botObject = false)
```
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`