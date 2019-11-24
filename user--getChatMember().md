<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L46">message->getChatMember()</a> get user information using [getChatMember](https://core.telegram.org/bots/api#getchatmember).

```php
function getChatMember($chat_id,$botObject = false)
```
* `$chat_id` **REQUIRED**: is the ID of the chat
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`