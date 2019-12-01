<a href="https://github.com/SilverOS/Silbot-Webhook/blob/8116be9457338e430aa7ed502f4f64d7d5d41c70/functions/objects.php#L308">callback_query->answer()</a> send a [answerCallbackQuery](https://core.telegram.org/bots/api#answercallbackquery) request using the id of the current callback query.

```php
function answer ($text=false,$show_alert = false,$url = false,$cache_time = false,$botObject=false)
```
* `$text` **OPTIONAL**: text parameter for the request
* `$show_alert` **OPTIONAL**: show_alert parameter for the request
* `$url` **OPTIONAL**: url parameter for the request
* `$cache_time` **OPTIONAL**: cache_time parameter for the request
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`