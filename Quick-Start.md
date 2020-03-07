Silbot is made to make everything faster and easier:

### Answering a callback query
```php
$callback->answer();
$callback->answer('This is an alert!',true);
```
### Setting or Getting a user MySQL Column
```php
$user->db->setColumn('state','search');
$user->db->state;
```
### Deleting a message
```php
$message->deleteMessage();
```
### Checking if a user is in a chat
```php
$user->isMember($chat->id);
```



