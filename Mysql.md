# Database Mysql
Silbot é già munito del supporto per Mysql tramite connessioni usando la classe [PDO](http://php.net/manual/en/book.pdo.php) definita sotto la variabile $db.
Se si intende fare una query si puó usare```
$db->query("QUERY");```
La base automaticamente crea una tabella,utilizzando le [credenziali nel config](https://github.com/SilverOS/Silbot-Webhook/wiki/config), chiamata come l'username del bot e al suo interno inserisce
* id: che é l'index della tabella
* chat_id: che é l'id della chat.
* username: che é l'username della chat.
* page: informazioni aggiuntive, impostata su ban per gli utenti bannati e su group per gli utenti che il bot ha visto nei gruppi.
Sono anche disponibili le funzioni username(); e id();
