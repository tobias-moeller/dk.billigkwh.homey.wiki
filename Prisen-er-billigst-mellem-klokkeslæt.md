![alt text](https://i.ibb.co/xGBcPmb/price-lowest-between-1.png)

 Dette flow bliver triggeret når den nuværende pris er billigst imellem 2 klokkeslæt. Dette flowkort kan gå over midnat, men kan ikke starte før klokken 15, da appen ikke har næste dags tider endnu. Her er nogle eksempler på hvad der er gyldigt.

| Fra klokken  | Til klokken   | Beskrivelse      |
| :----------: | :------------:| :--------------- | 
|      8       | 22            | Gyldig           |
|      0       | 22            | Gyldig           |
|      14      | 2             | Ikke Gyldig      |
|      14      | 0             | Ikke Gyldig      |
|      8       | 23            | Gyldig           |
|      15      | 5             | Gyldig           |
|      15      | 0             | Gyldig           |
|      15      | 14            | Gyldig           |


 ## Tokens
 Dette flowkort er der tokens til, som kan læses ud.
| Token             | Type          |Beskrivelse                   |
| ----------------- | :------------ | :--------------------------- | 
| Pris              | Nummer        | Den nuværende pris           |
