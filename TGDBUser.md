[TGDBUser](https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L116) does the same thing of [DBUser](https://github.com/SilverOS/Silbot-Webhook/wiki/DBUser) but with the universal table. It's automatically defined under `tgdb` var in [DBUser](https://github.com/SilverOS/Silbot-Webhook/wiki/DBUser) object.
So with a user object defined under $user you will be able to do:
```php
$user->db->tgdb->username;
```