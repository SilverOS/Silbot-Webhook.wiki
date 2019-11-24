The message class is one of the most important, it also creates user object, media objects..
This class is automatically managed by the update class. This function parses Telegram message object in format `$this->key = value`
Some variables are also semplified:
* "forward_from" => fwuser
* "forward_from_chat" => fwchat
* "from" => user
* "reply_to_message" => reply
* "forward_from" => fwuser

This class has also two methods: forwardMessage and deleteMessage.

**NOTE:** JSON objects that are not object in the framework will be associative arrays, so like $this->key['key2']['key3'];
# Parse Example

```json 
{
   "update_id":176446591,
   "message":{
      "message_id":84,
      "from":{
         "id":2134323,
         "is_bot":false,
         "first_name":"First Name",
         "last_name":"Last Name",
         "username":"Username",
         "language_code":"it"
      },
      "chat":{
         "id":141691961,
         "first_name":"Chat First Name",
         "last_name":"Chat Last Name",
         "username":"Username",
         "type":"private"
      },
      "date":1574603288,
      "reply_to_message":{
         "message_id":83,
         "from":{
            "id":815353819,
            "is_bot":true,
            "first_name":"Reply First Name",
            "username":"Reply Username"
         },
         "chat":{
            "id":141691961,
            "first_name":"Reply Chat Name",
            "last_name":"Reply Chat Last Name",
            "username":"Reply Chat Username",
            "type":"private"
         },
         "date":1574583910,
         "text":"Reply Message Text"
      },
      "text":"Message Text"
   }
}
```

Will create a new `user` object from `message => from`, a `new` chat object from `message => chat` and a `message` object from `message => reply_to_message` that creates a new `user` and `chat` object..
In other words defining a `message` object with `$message` you will be able to use this vars:
```php 
$message->text; //return "Message Text" so the message => text value
$message->from->id; //return "2134323", the value of message=>from=>id
$message->user->id; //Is an alias of $message->from->id
$message->reply_to_message->from->id; //Return "815353819", the value of message=>reply_to_message=>from=>id
$message->reply->from->id; //Alias of $message->reply_to_message->from->id;
```