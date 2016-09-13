In questo momento si possono inviare al client immagini o documenti

Bisogna prima caricare i files sul server telegram, basta inviare il contenuto nel bot e ricevere l'id.

    [
       {
          "ID":"HOME",
          "Text":"Benvenuto nel Menu del BOT",  
          "Button":[
             {"Text":"DEMO PDF","ID":"demopdf"},
             {"Text":"DEMO JPG","ID":"demojpg"}
        ]
       },
       {
          "ID":"demopdf",
          "Text":"Documento pdf DEMO",
          "Document":"XXXXXXXXXXXXX_xxxxxxxxxxxxxxxx"
       },
       {
          "ID":"demojpg",
          "Text":"Immagine demo DEMO",
          "Image":"XXXXXXXXXXXXX_xxxxxxxxxxxxxxxx"
       }
    ]