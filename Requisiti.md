# Hosting del bot
Per prima cosa c'è bisogno di un qualunque WebHosting, che può essere un VPS,o un hosting come [Altervista](http://www.altervista.org), la cui compatibilità è integrata nella base. 
- - -
# Dominio e certificato SSL
E' fondamentale anche ottenere un certificato SSL sul vostro Hosting. Generalmente è incluso con i webhosting a pagamento ma è disponibile anche per Altervista.
Ecco come ottenerlo:
## VPS
Su un VPS potete ottenere il certificato SSL in due modi:
1. Con [Let's Encrypt](https://letsencrypt.org/)
2. Con [CloudFlare](https://www.cloudflare.com)

Con entrambi i metodi avrete bisogno di un dominio, vi consiglio di ottenerne uno gratis da [Freenom](http://freenom.com). 
Una volta ottenuto il dominio dovrete [impostare i nameserver](https://support.cloudflare.com/hc/en-us/articles/205195708-Step-3-Change-your-domain-name-servers-to-Cloudflare) nel pannello di freenom a quelli di CloudFlare. A questo punto vi pasterà aspettare il trasferimento (Massimo 48 ore) e poi puntare un record A sull'ip del vostro VPS.

## Altervista
Su Altervista,invece, dovrete fare attenzione a scegiere **Spazio Web** e non blog alla registrazione. Se lo avete già fatto dovrete [passare ad Altersito](http://forum.it.altervista.org/i-servizi-di-altervista/268235-passare-ad-altersito.html).
Una volta che avrete ottenuto il vostro spazio web dovrete attivare sul pannello HTTPS, Cloudflare e Database(Necessario se volete utilizzare mysql). Poi andate nelle impostazioni di PHP e attivate le connessione Server to server. Inoltre consiglio di impostare la versione a PHP7, che è più sicuro. Durante il procedimento vi chiederà di verificare il vostro account inviando un SMS al numero di telefono indicato, voi non vi preoccupate e fatelo, è solo a scopo di verifica e non utilizzeranno il vostro numero per altro.
Entro 24 ore potrete avere un certificato SSL al vostro altervista.
Se non vi é chiara questa parte date un'occhiata a [@Altervistabot](http://t.me/altervistabot)