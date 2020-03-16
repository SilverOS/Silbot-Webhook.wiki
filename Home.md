# Silbot 

Silbot is a PHP framework based on OOP programming in PHP 7 with MySQL integration for Telegram bots. This framework easly provides many feature that can be useful for Developers.
If you need any help you can pm me on [@iTzSilver_YTbot](http://t.me/itzsilver_ytbot) or ask on our group [@SilverOSGrupposo](http://t.me/silverosgrupposo)

Silbot is made to make everything faster and easier:

### Sending a Message
```php
$bot->sendMessage($chat,'Hello!'); //first way
$bot->sendMessage($chat->id,'Hello!'); //second way
```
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
$user->isMember($chat);
```