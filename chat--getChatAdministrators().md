<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L202">user->getChatMember()</a> get the list of administrators of a chat using [getChatMember](https://core.telegram.org/bots/api#getchatadministrators).

```php
getChatAdministrators($botObject = false)
```
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`