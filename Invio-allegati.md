Si possono inviare al client immagini,documenti,voce, audio e video

Una possibilità è caricare i files sul server telegram, inviando il contenuto nel bot e ricevere l'id.

_Dal 3 ottobre è possibile specificare al posto dell'id, url della risorsa da inviare_

    [
       {
          "ID":"HOME",
          "Text":"Benvenuto nel Menu del BOT",  
          "Button":[
             {"Text":"DEMO PDF",  "ID":"demopdf"},
             {"Text":"DEMO JPG","  ID":"demojpg"},
             {"Text":"DEMO Video","ID":"demovideo"},
             {"Text":"DEMO Audio","ID":"demoaudio"}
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
       },
       {
          "ID":"demovideo",
          "Text":"Immagine demo Video",
          "Video":"XXXXXXXXXXXXX_xxxxxxxxxxxxxxxx"
       },
       {
          "ID":"demoaudio",
          "Audio":"XXXXXXXXXXXXX_xxxxxxxxxxxxxxxx"
       }
    ]


L'altra possibilità, per ora solo per le immagini, è indicare il link.


    [
       {
          "ID":"HOME",
          "Text":"Benvenuto nel Menu del BOT",  
          "Button":[
             {"Text":"DEMO JPG","  ID":"demojpg"}
        ]
       },
       {
          "ID":"demojpg",
          "Text":"Immagine demo DEMO",
          "ImageFromURL":"http://www.sito.it/immagini.jpg"
       }
    ]
