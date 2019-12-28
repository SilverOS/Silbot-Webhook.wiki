To use this you have to set database->active on true and insert your credentials in the [config](https://github.com/SilverOS/Silbot-Webhook/wiki/Config). After that are asked the names of two tables:
- universal_table => Created to work with more than one bot, there will be saved all the users and chats the bot see with Telegram information, even with forwarded messages or reply. The table contains 5 coloumns: <code>chat_id,username,name,lang,type</code>
- bot_table => Where the bot's users are saved, by default it only contains two coloumns: <code>chat_id, state</code>. This is made to do stuff with the code.

To <b>install the database you need to do a GET request to the webhook URL</b> with the parameter <code>install</code> after you configured the config.php file.

In some objects you will find the method db_save, this function when called saves the user in the bot's table. When called in the user object also creates a new variable, <code>$this->db</code>, that contains information of the bot's table about the user info and is DBUser object. This class also creare a new variable, ($this->db)->tgdb, where are stored Telegram information from the universal table.
In other words, if you have enabled the database you can do the following things:
* To get the value of a coloumn in bot's table `$user->db->coloumn` ex. `$user->db->state`
* To set the value of a coloumn in bot's table `$user->db->setColoumn('coloumn','value');` ex. `$user->db->setColoumn('state','pending')`
* To get the value of a coloumn Telegram universal table `$user->db->tgdb->coloumn` ex. `$user->db->tgdb->username`