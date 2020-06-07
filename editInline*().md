editInline*() [botApi](https://github.com/SilverOS/Silbot-Webhook/wiki/botApi) methods but with `$inline_message_id` instead of message ID and chat ID.
For example:
```php
$bot->editMessageText($chat,$message,'New Text'); //In normal chat
$bot->editInlineMessageText($inline_message_id,'New Text'); //In messages sent with inline mode
```
This applies to all botApi methods.