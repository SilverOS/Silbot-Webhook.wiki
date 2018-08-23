# Settaggio del Webhook
Attraverso il webhook Telegram potrà inviare al server gli update, quindi i messaggi, media ecc. che il bot riceve. 
Per impostarlo ci sono due modi:
1. Utilizzando [@DevToolsForBot](http://t.me/devtoolsforbot). Andate nel bot e seguite la procedura.
2. Manualmente, eseguendo direttamente la richiesta a telegram. Per farlo dovrete andare nel browser e visitare l'indirizzo http://api.telegram.org/botTOKEN/setWebhook?url=https://sottodominio.tuodominio.dom/cartellabot/index.php?api=TOKEN%26userbot=USERNAME%26admin=TUOID
Sostituendo TOKEN con il token del bot, USERNAME con l'username del bot (stando attento al case sensitive) e TUOID con il tuo ID di telegram per essere aggiunto agli admin del bot.