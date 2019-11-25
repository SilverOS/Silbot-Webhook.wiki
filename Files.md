# How it works

In the file <code>functions/botapi.php</code> there is the [botApi](https://github.com/SilverOS/Silbot-Webhook/wiki/botApi) class, where there are the functions to make requests to the botapi. In index.php is defined in <code>$bot</code>, so to send a message you can use <code>$bot->sendMessage('Chat_ID','Text');</code>.

Then, there is the file <code>functions/update.php</code> containing the [update](https://github.com/SilverOS/Silbot-Webhook/wiki/update) class whose purpose is to set variables, sort the update and, if set, save users in the database. The variables are set dinamically, the objects which do this are in <code>functions/objects.php</code>.

In conclusion, index.php make same important variables easier tu write and execute commands.php, where the bot's code should be written.

<b>You can include <a href="https://github.com/SilverOS/Silbot-Webhook/wiki/Config">config.php</a> in an external file to use the framework's functions and objects without elaborating an update</b>
- - -
# Plugins

There are two plugins folders:
- Plugins in <code>plugins/start</code> will be loaded before commands.php
- Plugins in <code>plugins/end</code> will be loaded after commands.php
To add a plugin just drop it in the needed folder
- - -
# 