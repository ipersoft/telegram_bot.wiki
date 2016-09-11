Per passare da un messaggio ad un altro bisogna aggiungere i button di callback.
Ogni tasto usa la descrizione Text e il link per il prossimo messaggio ID


    {
        "ID":"HOME",
        "Text":"Benvenuto nel Menu del BOT",
        "Button":[
                   {"Text":"Info BOT","ID":"INFO"}
                 ]
    }



    {
        "ID":"INFO",
        "Text":"BOT DEMO",
        "Button":[
                   {"Text":"Menu precedente","ID":"HOME"}
                 ]
    }