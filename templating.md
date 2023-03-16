# Templating Engine

Een templating engine is een component die in de server.js wordt gedefinieerd en gebruikt.
Vanuit de dynamische HTML pagina kan je dynamische elementen roepen, denk aan profiel namen, of leeftijd. Dit zijn allemaal dynamische waardes die voor bijna elke gebruiker wel verandert. Hiervoor is een systeem bedacht om binnen de HTML de pagina dynamisch te kunnen maken.

De naam templating komt van het maken van templates, stel je voor dat je 1 miljoen gebruikers had op je site, die allemaal een eigen profiel pagina willen, dan zou het ontzettend moeilijk en zwaar voor de server zijn om 1 miljoen HTML paginas te creëren. Daarom gebruiken we dus templating, zo maak je 1 template voor een profiel pagina en zet je alle dynamische elementen in het bestand.

Dan rendert de browser vanuit de server de template met de bijbehorende dynamische elementen.

Deze elementen kunnen vanuit een database of bijvoorbeeld een JSON bestand komen.
In mijn geval maak ik gebruik van een database.

![templating](https://user-images.githubusercontent.com/60386159/225748308-d52a18ef-2039-4c32-b7af-58a2e7eb953e.png)

## Views
Om structuur aan te brengen in je applicatie kan je een mapje genaamd "views" maken.
In de views map plaats je alle pagina's die je moet gebruiken met je templating engine. Zo behoud je structuur en wordt het niet allemaal zo rommelig

![views](https://user-images.githubusercontent.com/60386159/225754384-21d37c89-6391-4fb4-bd99-14d59f957415.png)

De server.js kan deze templates nu gebruiken tijdens het renderen van paginas.

## Public
Je wilt niet dat iedereen zomaar alle fotos van je kan zien, daarom moeten bepaalde data wel en niet voor het publiek openbaar zijn.
Wel zijn er bestanden waar iedereen bij moet kunnen, denk aan de css styling van je paginas, of bijvoorbeeld je logo.

Hiervoor wordt er binnen Express.js een static functie aangeroepen, dan weet de server welke map openbaar is voor iedereen.
Je doet dat als volgt:

![expressstatic](https://user-images.githubusercontent.com/60386159/225754972-47141622-049e-49e8-83e1-b1b0a18c7f2f.png)
![public](https://user-images.githubusercontent.com/60386159/225755519-8323fbf8-b3b2-4b8c-8d9b-9c82e44ae6e0.png)



## EJS VS Handlebars(Mustache)
![ejs](https://user-images.githubusercontent.com/60386159/225748449-680fe777-d39f-4bbb-81f2-740ffd1d9342.png) VS ![handlebars_logo](https://user-images.githubusercontent.com/60386159/225748610-a4b45629-7565-4de4-a6bb-510c48ed4339.png)

Beiden zijn prima voor gebruik en beiden zijn goed in z'n eigen manier.

Wat het grote verschil is tussen EJS en Handlebars is dat Handlebars simpeler te gebruiken is en bredere compatibility heeft. EJS heeft meer features en performance heeft dan Handlebars. EJS is net wat moeilijker om te gebruiken dan Handlebars, maar in mijn mening is het het zeker waard.

EJS werkt net wat beter met de express.js framework die wij gebruiken voor ons project. Dat is de grootste reden dat ik voor EJS heb gekozen.


## EJS die ik heb gebruikt

Met een templating engine hoeven we niet meer voor elke pagina een header en footer te maken.
Deze kunnen we nu zogenoemde "Partials" maken.
Dat zijn secties code die we kunnen aanroepen in een andere pagina.

Hier een voorbeeld van de header partial:

![headerpartial](https://user-images.githubusercontent.com/60386159/225753477-3ad2c23f-50c7-469d-991c-1f9ee3910a2a.png)

En hier eentje voor de footer

![footer](https://user-images.githubusercontent.com/60386159/225758232-48ba63a1-9c3a-4827-9bd6-8f3cc6c4d9ce.png)

Door dit stukje code roept hij de "header" file.
Als je goed kijkt zie je dat er ./header staat.
de **./** betekent in de huidige directory (wat dus in dit geval de views map is), hij kijkt daar en vind een header.ejs file.

![ejs2](https://user-images.githubusercontent.com/60386159/225756944-55e228ff-5f2c-4315-9518-cf3c504b5c64.png)

Ik heb met groen alle EJS onderstreept in deze snippet.
De logica hier achter is dat ik voor elke persoon die op de likesList staat een table row creëer.
```
<% likesList.forEach(likes => { %>
```
likesList = roepnaam die de variabele likes bijhoudt.

forEach = voor elke persoon hiervoor (een kleine loop dus eigenlijk)

Nu kan ik de database collection data gebruiken, dat zie je mij ook doen bij bijvoorbeeld:
```
<%= likes.name %>
```

Hierdoor pakt hij de "name:" van de database en weergeeft hem dynamisch.
Deze kunnen we verder stylen met CSS of in elementen stoppen met HTML.

We sluiten helemaal onder de code met
```
<% }) %>
```
Tussen de <% %> zitten de curly bracket en bracket om de functie te sluiten.