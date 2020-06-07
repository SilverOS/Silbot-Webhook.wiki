[TGDBUser](https://github.com/SilverOS/Silbot-Webhook/blob/889926a7fe0c573f534d8ebe1bf1d9f4bb989150/functions/objects.php#L137) does the same thing of [DBUser](https://github.com/SilverOS/Silbot-Webhook/wiki/DBUser) but with the universal table. It's automatically defined under `tgdb` var in [DBUser](https://github.com/SilverOS/Silbot-Webhook/wiki/DBUser) object.
So with a user object defined under $user you will be able to do:
```php
$user->db->tgdb->username;
```
You can call it by ID or Username
```php
$us = new TGDBUser(14128832); // Call By chatID
$us = new TGDBUser('iTzSilver_YT'); //Call by username (not case-sensitive)
```