[callback_query](https://github.com/SilverOS/Silbot-Webhook/blob/8116be9457338e430aa7ed502f4f64d7d5d41c70/functions/objects.php#L291) class parses [callback_query](https://core.telegram.org/bots/api#callbackquery) JSON objects in format `$this->key = value` (like [message](https://github.com/SilverOS/Silbot-Webhook/wiki/message) class) and creates a [user](https://github.com/SilverOS/Silbot-Webhook/wiki/user) class for `from` key and a [message](https://github.com/SilverOS/Silbot-Webhook/wiki/message) class from `message` key.

This class has also one method, [answer()](https://github.com/SilverOS/Silbot-Webhook/wiki/answer()).

