# Api Research

## Wat zijn API's?

API staat voor Application Programming Interface. Een API zorgt er voor hoe software componenten met elkaar communiceren en handelen. Het kan gebruikt worden voor communicatie tussen bijvoorbeeld een database of een systeem zelf. API kan gebruikt worden om van alle soorten taken uit te voeren, voor veel dingen bestaan al API's die gewoon op het internet staan. API's zorgen dat data op de juiste manier wordt gebruikt door developers.

## Web API's en Data API's

### Web API

We zien web API's overal in ingebouwt zonder dat je het ooit merkt, het is een norm geworden hoe wij denken dat een site zomaar van alles doet, terwijl er nagedacht is er over aan de achterkant.

Je drukt perongeluk weg op een web-pagina waar je nog niet hebt opgeslagen, de web-api laat een [window alert](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert) zien die vraagt of je je keuze wilt bevestigen:

![image](https://user-images.githubusercontent.com/60386159/225813296-4856b937-a0c4-45b7-9eec-266271f9ac44.png)

of je zoekt het weer op, zonder dat je het weet gebruikt de [GeoLocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) je locatie om het weer voor je op te zoeken in jouw buurt.

![image](https://user-images.githubusercontent.com/60386159/225813904-f75f17f5-f182-43ea-968f-3c6b8713da21.png)


Nog een voorbeeld, je krijgt een bericht op je Whatsapp Web en door de [Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API) verschijnt er een notificatie op je beeldscherm.

![image](https://user-images.githubusercontent.com/60386159/225813738-603d17d8-ac54-4ca0-9e7f-67d3cda99b83.png)

### Data API

Data API's zien er een klein stukje anders uit, dit zijn vaak links die je kan fetchen om data te krijgen van de gewenste API.

Hier een voorbeeld:

Je wilt een pickup line voor je eerste chat bericht maar je weet niet wat je moet zeggen?

Heb je gehoord van [Pickup Line API](https://vinuxd.vercel.app/)
Deze genereert elke keer van de API EndPoint: /api/pickup, een leuke pickup line, hier een voorbeeld:

![image](https://user-images.githubusercontent.com/60386159/225814747-cda73415-33e3-49fc-bd42-541ed3a47ec4.png)

Je kan ook je eigen API maken, tegenwoordig is er een groot te kort aan API ontwikkelaars :).
Dit heb ik gedaan om mijn data uit mijn database te updaten. Je kan meer [hierover](https://github.com/HibbaYT/BlokTech/wiki/structure) lezen. Ik leg daar uit hoe ik de data update op de database doormiddel van de link een API endpoint te maken.

Een andere voorbeeld is een crypto site, stel je voor je moet een exchange bouwen, dan ga je niet elke crypto die je aanbied elke seconde handmatig de prijs updaten. Er zijn API's hiervoor, denk maar eens aan [CoinMarketCap API](https://coinmarketcap.com/api/). Zo kan jij filteren op de crypto's die je wel en niet wilt weergeven, en welke data hiervan.

![image](https://user-images.githubusercontent.com/60386159/225815547-40d44b4f-7e83-4510-85df-953a4942b63c.png)


## Secure context
Security first. Niet elke API kan zomaar gebruikt worden, stel je voor je bezoekt een sketchy **http** website en die gebruikt ineens je camera en microfoon om van alles mee te doen. Hiervoor is er beveiliging toegevoegd, namelijk Secure Context:

![image](https://user-images.githubusercontent.com/60386159/225815891-e0df4bd7-4089-4698-9e78-f03f6e4b7592.png)

Als een API Secure context bevat, betekent het dat de website secure moet zijn met een `SSL` certificaat. Oftewel een **https** link. Daarmee bevestigen ze dat de verbinding beveiligd is en ze met de voorwaarden van het secure internet eens zijn.

## Browser compatibility
Het klinkt bijna te goed om waar te zijn, maar naast dat de link vaak https moet zijn, moet de browser ook nog eens compatible zijn voor de API, met data api's heb je hier geen probleem mee, maar met Web API's wel.

Hier is een voorbeeld van een Web API compatibility lijst voor browsers:

![image](https://user-images.githubusercontent.com/60386159/225816498-93216e93-52d0-4e4b-b1cb-dac2e28b549e.png)

## Welke API's wilde ik gaan gebruiken?

Na wat goed rondkijken op de [developer.mozilla.org](https://developer.mozilla.org/en-US/) site ben ik een aantal API's tegengekomen zoals Web Notifications API, echter later kwam ik er achter dat deze alleen met secure context gebruikt kon worden. Hetzelfde geldde voor [GeoLocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) waarmee ik in de chat het uurverschil wilde uitrekenen, maar ik steeds een `403 forbidden gateway` error kreeg, omdat mijn lokale webserver niet secure is.

Hetzelfde ging direct ook voor [CookieStore API](https://developer.mozilla.org/en-US/docs/Web/API/CookieStore), waar ik de gebruiker zijn chats wilde opslaan, maar ik geen toegang tot kreeg.

Uiteindelijk heb ik de [Window API](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert) gebruikt en een API voor mijn database
