# Database Structure

# Wat doet een database?
Een database is een plek waar zoals de naam de data based wordt. Meer dingen dan dat wij denken zijn databases, zoals een excel sheet bijvoorbeeld.
Een database kan lokaal maar ook in de cloud gehost worden. Het is een gestructureerde verzameling van data die is opgeslagen, we kunnen deze data gebruiken in onze applicaties door connectie te maken met de database in de `server.js`.

Zo kunnen we de data van de database dynamisch weergeven op onze web app.


# Hoe heb ik mijn database ingericht en gebruikt?

![image](https://user-images.githubusercontent.com/60386159/225800176-84ac8dba-d158-46ab-9e5f-ca0f4ad32e10.png)

Dit is hoe een datacluster er uit zie via [MongoDB](https://www.mongodb.com/)

![image](https://user-images.githubusercontent.com/60386159/225800490-046ad192-cd5d-41c0-91ab-3081bcb9af8d.png)

Dit is hoe ik mijn Database had genoemd en hoe de collectie heet.

![image](https://user-images.githubusercontent.com/60386159/225800572-1230b558-5104-46ba-bd67-fc69596ee122.png)

En dit is hoe de collection data er uit zag.

## Connectie maken

### [Mongoose](https://mongoosejs.com/)

Mongoose is een framework van MongoDB, denk er zo over na, met Mongoose kan je makkelijker MongoDB gebruiken.

_Hier kom ik later op terug in het stukje schema._

Om Mongoose te kunnen gebruiken moeten we hem eerst oproepen:

![image](https://user-images.githubusercontent.com/60386159/225801819-fb5d3d41-2b4f-4b19-8db5-92248b96dbae.png)

Voor nu: De connectie string.
Ik heb de port listener weg gehaald verplaatst naar een functie die ik start noem.
In deze functie connecten we de database met Mongoose eerst voordat we de port openen.

![image](https://user-images.githubusercontent.com/60386159/225801269-d07fa1ba-7b73-4c97-b1c9-e2eb403e7fa9.png)

Zoals je ziet gebruiken we een `await` en `async` methode, we gebruiken de async om nogsteeds connectie met de database te maken ook al is het niet in synchroon.
We gebruiken de 'await' functie omdat we niet precies kunnen weten hoelang het duurt om connectie te maken met de database, dus hier wachten we er gewoon op, of het langer of korter zou duren maakt dus niet uit.

De `.connect` is een functie die mongoose ingebouwd heeft, waardoor connectie korter geschreven kan worden dan MongoDB.
We geven de parameter uri mee, wat we boven in de applicatie hebben gedefinieerd:

![image](https://user-images.githubusercontent.com/60386159/225802094-543635d6-ed6b-4068-9ce9-48593f5e9cb4.png)

We roepen dus de .connect functie op naar onze uri link, wat dus onze connection string voor MongoDB is.


## Schema

Als we vooruit denken moeten we nadenken over hoe het registreer proces straks zou verlopen in de database.
Hiervoor heb ik een beetje getest met Mongoose, ik heb profiel Schemas gemaakt en deze gesavet in de database.
Ook heb ik de collection gemaakt via de server.js code.

Wat belangrijk is hiervoor, is dat we de database in de connection string al definieeren, zodat Mongoose het straks direct naar de juiste database stuurt. Dit is het stukje code er achter.

![image](https://user-images.githubusercontent.com/60386159/225802850-bce58c59-d042-4310-80b1-533d85fd555d.png)

Hier laat ik zien wat hoe het schema er uit ziet van de profiles collection.

met het stukje hieronder, kunnen we defineren dat de const CustomerSchema, dus in de collectie profiles wordt opgeslagen.

`module.exports = mongoose.model("profiles", customerSchema);`

Dit kan ik straks gemakkelijk implementeren in mijn code om profielen aan te maken.

## Key's en values

mijn database bestaat uit 6 gebruikte keys

![image](https://user-images.githubusercontent.com/60386159/225803819-7d038d18-6d92-4520-9a19-e1435effb71c.png)

Namelijk
- _id
- name
- age
- pic
- likeback
- liked

**Fun fact: Mongoose maakt automatisch een 7e key aan genaamd `__v`** wanneer je gebruikers upload via een schema maar hier doen wij verder niks mee.

Deze keys en values manipuleer ik om de data dynamisch te showen in de EJS bestanden.


