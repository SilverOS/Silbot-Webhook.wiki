<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L272">message->forwardMessage()</a> forwards the message to a chat using [forwardMessage](https://core.telegram.org/bots/api#forwardmessage).

```php
function forwardMessage ($chat_id,$botObject = false)
```
* `$chat_id` **REUQIRED**: is the ID of the chat to forward the message
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`