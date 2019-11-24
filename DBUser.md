[DBUser](https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L89), automatically defined in [user](https://github.com/SilverOS/Silbot-Webhook/wiki/user) and [chat](https://github.com/SilverOS/Silbot-Webhook/wiki/chat) objects under the variable `db` if the method [db_save](https://github.com/SilverOS/Silbot-Webhook/wiki/db_save()) is called, is a useful class that parse MySQL columns and values of the bot's table. TGDBUser does the same thing but with the universal table and is also automatically called in DBUser objects. 
This class also has one method, [setColumn()](https://github.com/SilverOS/Silbot-Webhook/wiki/setColumn())
# Parse Example
If you have a bot table with two (or more) columns (chat_id,state), this class creates two variables selecting from the database where the chat_id value is equal to the user/chat's id:
```php
$this->chat_id; //Has the chat_id value
$this->state; //Has the state value
```
So if we consider a `user` object defined with the variable `$user` we can use:
```php
$user->db->chat_id; //Has the chat_id value
$user->db->state; //Has the state value
```