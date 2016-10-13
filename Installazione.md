Il webserver deve supportare Microsoft .NET Framework 4.5.2. (Aruba, Azure)

Per l'installazione del software bisogna caricare i files contenenti nella cartella Deploy

https://github.com/ipersoft/telegram_bot/tree/master/Deploy

I files della cartella BIN vanno caricati nella cartella BIN che si trova sul server.

Gli altri files possono essere copiati in una sottocartella.

Bisogna: 
- attivare un database Firebase (https://firebase.google.com/)
- configurare il file admin.json per Firebase e l'invio email per i log di errore
- configurare il file config.json con nome bot, token e percorso dove recuperare il json dei menu.
