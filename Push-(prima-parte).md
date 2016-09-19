E' possibile inviare dei messaggi push divisi per categorie.

Per abilitare un utente alla ricezione di una categoria bisogna creare un menu che abilita/disabilita la ricezione del canale.

L'**ID** rappresenta la categoria poi usata per l'invio del messaggio push, **Enabled** abilita o disabilita la categoria per il singolo utente.

"Push":{"**ID**":"demopush","**Enabled**":false}


    [
       {
          "ID":"HOME",
          "Text":"Benvenuto nel Menu del BOT ",
          "Button":[
             {"Text":"Abilita Push","ID":"pushdemo_on"},
             {"Text":"Disabilita Push","ID":"pushdemo_off"}
          ]
       },
       {
          "ID":"pushdemo_on",
          "Text":"Push abilitato",
          "AlertText":"Push abilitato",
          "AlertShow":true,      
          "Push":
             {"ID":"demopush","Enabled":true}
       },
       {
          "ID":"pushdemo_off",
          "Text":"Push disabilitato",
          "AlertText":"Push disabilitato",
          "AlertShow":false,      
          "Push":
             {"ID":"demopush","Enabled":false}
       }   
    ]