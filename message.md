The message class is one of the most important, it also creates user object, media objects..
This class is automatically managed by the update class. This function parses Telegram message object in format `$this->key = value`
Some variables are also semplified:
* "forward_from" => fwuser
* "forward_from_chat" => fwchat
* "from" => user
* "reply_to_message" => reply
* "forward_from" => fwuser
This class has also two methods: forwardMessage and deleteMessage