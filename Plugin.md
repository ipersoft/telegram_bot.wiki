E' possibile inviare testo recuperandolo da fonti esterne.
Il testo recuperato viene cosi inviato direttamente all'utente.

In questo caso si usa al posto di Text il comando TextFromURL

    [
       {
          "ID":"HOME",
          "Text":"Benvenuto nel Menu del BOT",    
          "Button":[
             {"Text":"Meteo","ID":"meteodesio"}
          ]
       },
       {
          "ID":"meteodesio",
          "TextFromURL":"http://www.meteodemo.it/meteo.php"
       }
    ]