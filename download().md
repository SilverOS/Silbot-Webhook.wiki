<a href="https://github.com/SilverOS/Silbot-Webhook/blob/8116be9457338e430aa7ed502f4f64d7d5d41c70/functions/objects.php#L308">(Every main media object)->download()</a> downloads a media with [getFile](https://core.telegram.org/bots/api#getfile) using the file's file_id. The requests are made using [file](https://github.com/SilverOS/Silbot-Webhook/wiki/file) object

```php
function download ($path = false,$botObject = false)
```
* `$path` **OPTIONAL**: path to download the file, if false return the file content.
* `$botObject` **OPTIONAL**: is a <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/botApi">botApi</a> object, if not defined uses a global variable `$bot`