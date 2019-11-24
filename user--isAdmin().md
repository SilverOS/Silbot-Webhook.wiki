<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L55">user->isAdmin()</a> check id a user is admin of a group or a channel using [getChatAdministrators](https://core.telegram.org/bots/api#getchatadministrators). It returns `true` if the user is admin or `false` if it's not admin.

```php
function isAdmin($chat_id,$botObject = false)
```
* `$chat_id` **REQUIRED**: is the ID of the chat where check if the user is admin
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`

