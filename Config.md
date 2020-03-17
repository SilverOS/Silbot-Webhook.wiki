In the [config.php](https://github.com/SilverOS/Silbot-Webhook/blob/f3db1b094a53627cec7723d4467a0bff513d16f4/config.php#L4) file you will find an array, $config, where you can set pre-defined values for some botapi variables if not included in the function, such as <code>disable_notification</code>. You can also set if you want a MySQL database.
Important values:

* **connection_close**: This option will stop the connection with the botApi, that won't wait for the update
* **object_response**: This option will automatically return the response of requests to Telegram as [response](https://github.com/SilverOS/Silbot-Webhook/wiki/response) Object.
* Database
  * **bot_table**: This is the table where you are supposed to insert values information of the user <b>related to the single bot</b>
  * **universal_table**: This is the table supposed to work with all your bots: this saves <b>only Telegram information</b> of users
* **parse_mode**: The default formatting option used by Telegram to set your messages, it can be "HTML", "markdown" or "none"
