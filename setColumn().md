The [setColumn()](https://github.com/SilverOS/Silbot-Webhook/blob/6da5e49d896c202ae43cd1702ad99c08e3b23b84/functions/objects.php#L109) method is made to easly change a value of a column for a user without repeating the query for a [DBUser](https://github.com/SilverOS/Silbot-Webhook/wiki/DBUser) or [TGDBUser](https://github.com/SilverOS/Silbot-Webhook/wiki/TGDBUser) object.
```php
function setColoumn ($column,$value)
```
* `$column` **REQUIRED**: is the column, please **pay attention** to this argument, if you put a variable in it, it can be vulnerable to a SQL Injection
* `$value` **REQUIRED**: the value to insert in the column
# Some Example
So if we consider a user object defined with the variable $user we can use:
```php
$user->db->setColumn('state','pending');
```