Il bot è in grado di memorizzare l'ultima posizione inviata dall'utente e rispondere con un menù specifico preconfigurato.
I tasti con il simbolo $ fanno capire al bot di eseguire una ricerca utilizzando ID come categoria e la distanza come attivatore per l'invio del messaggio.

    {
        "ID":"HOME",
        "Text":"Benvenuto nel Menu del BOT, Invia la tua posizione"
    }
    ,
    {
        "ID":"POSITION",
        "Text":"BOT DEMO",
        "Button":[
            {"Text":"DAE","ID":"DAE$"},
            {"Text":"PARCHIMETRO","ID":"PM$"}
            ]
    }
    ,
    {
        "ID":"DAE$_1",
        "Text":"DAE PARROCCHIA - ORATORIO S.GIOVANNI BATTISTA",
        "Latitude": "45.621237",
        "Longitude": "9.209033",
        "Distance": 2000,
        "Button":[{"Text":"Mappa","URL":"maps.google.it"}]
    }
    ,
    {
        "ID":"PM$_1",
        "Text":"Parchimetro Via Matteotti 28",
        "Latitude": "45.621237",
        "Longitude": "9.209033",
        "Distance": 500,
        "Button":[{"Text":"Mappa","URL":"maps.google.it"}]
    }

