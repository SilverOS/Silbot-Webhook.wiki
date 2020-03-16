[message->toHTML()](https://github.com/SilverOS/Silbot-Webhook/blob/4f8fc6d51a613b4029665662d873a26a894b1688/functions/objects.php#L335) returns the HTML string containing message's text.
```php
function toHTML()
```
This was made using [entityParser](https://github.com/SilverOS/Silbot-Webhook/wiki/entityPraser) class, which was programmed by @davtur19 ([original repository](https://github.com/davtur19/TelegramEntityParser))
## Example:
```php
$message->toHTML();
```