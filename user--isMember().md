<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L70">user->isMember()</a> check id a user is member of a group or channel using [getChatMember](https://core.telegram.org/bots/api#getchatmember). It returns `true` if the user is in the chat or `false` if it's not in the chat.

```php
function isAdmin($chat_id,$botObject = false)
```
* `$chat_id` **REQUIRED**: is the ID of the chat where check if the user is joined
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`
