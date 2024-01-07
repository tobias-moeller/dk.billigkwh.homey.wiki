![alt text](https://i.ibb.co/XjkkFXm/price-period-lowest-between.png)

 Dette flow bliver triggeret når den billigste sammenhængende periode begynder mellem to klokkeslæt. Perioden kan ikke være større end tidsintervallet mellem de to klokkeslæt. Dette flowkort kan gå over midnat, men kan ikke starte før klokken 15, da appen ikke har næste dags tider endnu. Her er nogle eksempler på hvad der er gyldigt.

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

## Sådan beregnes den billigste periode

Hvis vi tager dette kort med disse argumenter. Kan vi gå ud fra det.
 ![alt text](https://imgbb.com/"><img src="https://i.ibb.co/gPK5j5K/example-lowest-period-between.png)

Her er der 4 klokkeslæt vi kan beregne priser ud fra (15, 16, 17, 18).
Da vi har en periode på 3 timer, går vi igennem listen med klokkeslæt med alle muligheder for sammenhængende timer og beregner gennemsnittet for hver mulighed, til vi har fundet den billigste. Jeg har lavet et grafisk eksempel nedenfor. I dette eksempel vil flowet udløses kl 15, da gennemsnitsprisen er billigst i de næste timer.

 ![alt text](https://i.ibb.co/5c8wvSq/algorithme.png)