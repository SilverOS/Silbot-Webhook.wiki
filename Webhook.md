To set the bot's webhook you have to do a setWebhook request to the botAPI using this format:
<code>https://api.telegram.org/botTOKEN/setWebhook?url=https://your.server.com/path/index.php?token=TOKEN</code>

You can also use <a href='http://t.me/devtoolsforbot'>@DevToolsForBot</a> using Imposta Webhook and writing first the token and next the url to your server in format <code>https://your.server.com/path/index.php?token=TOKEN</code>
After that if you want to install the database you need to do a **GET request with install parameter to the webhook**