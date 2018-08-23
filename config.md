# Config
Dal config potete configurare a vostro piacimento la base, lo potete trovare in index.php.
* db: Indica se vuoi utilizzare un database predefinito (true o false)
* tipo_db: Indica che genere di database vuoi se db é attivo(mysql o json)
* altervista: Se stai utilizzando mysql indica se stai utilizzando altervista (true o false)
* antiflood: Indica se vuoi utilizzare l'antiflood predefinito di Silbot configurabile in antiflood.php (true o false)
* ip: Se utilizzi un VPS e mysql inserisci l'host del database(predefinito localhost)
* user: Se utilizzi un VPS e mysql inserisci l'user del database(predefinito root)
* psw: Se utilizzi un VPS e mysql inserisci la password del database
* database: Se utilizzi un VPS e mysql inserisci il nome del database
* action: Inserisci se vuoi che il bot mostri "sta scrivendo..." prima di inviare un messaggio.(true o false)
* parse_mode: Inserisci la formattazione predefinita(HTML, Markdown o none)
* disabilitapreview: Scegli se disabilitare la preview dei link (true o false)
* tastiera: Scegli il tipo di tastiera preferito. (reply o inline)
* funziona_modificati: scegli se far funzionare i messaggi modificati (true o false)
* funziona_inoltrati: scegli se far funzionare i messaggi inoltrati (true o false)
# Admin
Per aggiungere degli utenti alla lista degli admin basterà inserirli nell'array $admin in index.php. 
Inoltre é disponibile la variabile $isadmin che controlla se un utente é admin.
