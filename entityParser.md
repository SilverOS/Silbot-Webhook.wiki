[entityParser](https://github.com/SilverOS/Silbot-Webhook/blob/4f8fc6d51a613b4029665662d873a26a894b1688/functions/objects.php#L775) class has been programmed by @davtur19
([original code](https://github.com/davtur19/TelegramEntityParser)) and parses messages' nested entities. It is used in [message->toHTML()](https://github.com/SilverOS/Silbot-Webhook/wiki/message-toHTML)
### Usage
```php
$entityParser = new entityParser();
$html = $entityParser($message->text,$message->entities);
```