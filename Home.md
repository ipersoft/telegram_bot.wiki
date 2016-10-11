Istruzioni per la configurazione JSON per il BOT telegram

Il motore che interpreta la configurazione JSON è stato realizzato in VB.NET con Visual Studio 2015.

Una volta caricato il sorgente bisogna riscaricare i pacchetti NuGet.

Per l'utilizzo basta un web service Windows e un account Google Firebase usato come database.

admin.json e config.json sono i files da inserire nella stessa cartella delle pagine aspx per la configurazione.

Il software è stato pensato per gestire diversi bot in modo da dover aggiornare solo una dll per avere tutti i Bot aggiornati.

Per configurare il webhook di telegram

`https://api.telegram.org/botTOKENBOT/setWebhook?url=https://www.miosito.it/hook.aspx?bot=NOMEMIOBOT`



Esempio di BOT:

https://telegram.me/InfoCittaBot

https://telegram.me/InfoCittaMonzaBot

https://telegram.me/DemoIpersoft

https://telegram.me/DesioServiziComunali_bot