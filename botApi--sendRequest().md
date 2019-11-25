<a href="https://github.com/SilverOS/Silbot-Webhook/blob/6e71d37827a04b3c21b2d3dc80ce08e7e9e1ff1f/functions/botapi.php#L15">botApi->sendRequest()</a> sends a generic request to Telegram bot API.

```php
function sendRequest($method, $args = [], $response_type = false)
```
* `$method` **REQUIRED**: is the [method](https://core.telegram.org/bots/api#available-methods) for the request
* `$args` **OPTIONAL**: associative array containing the parameters of the request
* `$response_type` **OPTIONAL**: is the type of response to return, if set to **raw**, it will return the raw json, if set to object will return the response as [response](https://github.com/SilverOS/Silbot-Webhook/wiki/response) object. If not defined will use the value of `decode_response` from the [config](https://github.com/SilverOS/Silbot-Webhook/wiki/Config).