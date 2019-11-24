<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L211">chat->exportChatInviteLink()</a> create and get new invite link for a chat using [exportChatInviteLink](https://core.telegram.org/bots/api#exportchatinvitelink). This method returns the chat link as string.

```php
function exportChatInviteLink($botObject = false)
```
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`