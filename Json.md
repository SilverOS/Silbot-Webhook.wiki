# Database JSON
Il supporto per i database JSON é integrato in Silbot dalla versione 0.9
É un genere di database molto semplice e consigliato per chi ancora con mysql non se la cava bene.
Il file principale del database é database.json ed é decodificato sotto la variabile `$dbcontent`.
Il database é composto da un array composto da array aventi come index i chat_id di chi usa il bot, contenente:
* chat_id: l'id della chat
* username: l'username dell'utente
* page: note aggiuntive, ban se un utente é bannato, group se é stato visto dal bot in un gruppo.

La base dispone delle funzioni id(); username(); e jsonsave();
**NOTA** jsonsave sempre prima di un exit; o il file non verrà salvato.