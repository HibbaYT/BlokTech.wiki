# Wat zijn Linters?

Een linter is een tool/extensie die gebruikt kan worden om de code die je schrijft te controleren. Een linter analyseert je code om te dubbelchecken of elke stukje code wel nodig is, als er ooit een variabele is aangemaakt die nooit wordt gebruikt zal een linter hier een error message bij aangeven of het weghalen.

Linters letten op inconsistente gebruik van code en probeert het tijdens het schrijven al te analyseren, zodat je fouten kan verminderen voordat ze ontstaan. Zo is de code overzichtelijker en makkelijker aan te passen of te onderhouden.

Dit is een stukje voorbeeld:

![linter](https://user-images.githubusercontent.com/60386159/225698757-d2f17159-cc14-41fe-bebf-1c8489e31dee.png)

Vaak komen code editors al met een standaard linter, maar deze zijn vaak vrij minimaal.

Je kan daarom een Linter zelf installeren en de "strengheid" van de controle bepalen.

## Wat is het verschil tussen Linters?

Veel linters specialiseren zich op één taal, sommigen doen het voor meerdere talen.

### [ESLint](https://eslint.org/)
ESLint is een linter voor JavaScript, het is flexibel met de configuratie en programmeurs kunnen hun eigen instellingen toepassen, zou je bijvoorbeeld niet willen dat er een bepaalde code wordt gecheckt, dan kan je dat gemakkelijk instellen in de configuratie file. Ook is de documentatie vrij duidelijk en simpel en is de site fatsoenlijk en modern. ESLint heeft een grote community en daardoor wordt het regelmatig geupdate en worden er hier en daar nieuwe functies toegevoegd. ESLint is ook de populairste JavaScript linter momenteel.

![ESLint](https://user-images.githubusercontent.com/60386159/225711485-e68f88ec-ff3d-4a58-94e1-49a12e5c4612.png)


### [JSLint](https://www.jslint.com/)
JSLint is een van de oudste linters en heeft daardoor vrij weinig configuratie opties. Hierdoor is de Linter vrij streng op alles wat hij controleert en kan hij zomaar een stuk code van je verwijderen. JSLint lijkt een vrij oude tool te zijn. Zo is de site wat verouderd en lijkt de community afgenomen te zijn.

![JSLint](https://user-images.githubusercontent.com/60386159/225711637-64040198-b415-4401-8a12-e26884b76dc7.png)


### [JSHint](https://jshint.com/)

JSHint is een goede alternatief van ESLint, het lijkt ook veel op elkaar qua hoe je het moet gebruiken, maar wat het grote verschil is tussen JSHint en ESLint is dat JSHint minder configuratie opties heeft en de community het minder ondersteunt. ESLint heeft met een paar extra configuratie opties de strijd gewonnen tussen de JavaScript Linters

![jshint](https://user-images.githubusercontent.com/60386159/225712417-69908d7f-c6bf-4559-9024-cfcef07f8605.png)


### [TSLint](https://palantir.github.io/tslint/)
Niet elke linter is voor JavaScript, TSLint is een Linter voor TypeScript, dat is een andere taal die wel veel lijkt op JavaScript. De oude JavaScript kan je wel bijna zeggen. TSLint kan inprincipe nog een gedeelte JavaScript Linten, maar heeft minder ondersteuning hier voor. Ook staat er op de website dat er geen plannen zijn om deze Linter nog te ondersteunen sinds 2019 omdat vrijwel alles is overgestapt naar JavaScript.

![TSLint](https://user-images.githubusercontent.com/60386159/225712925-d48b3156-cdb7-45f0-a7ab-7c4c582ff0af.png)

### Hoe gebruik ik ESLint?
ESLint kan net zoals MongoDB als een module worden geïnstalleerd voor je app, maar ook via Visual Studio Code bij de extensions paneel. Ik heb beide manieren geprobeerd en vond dat de module iets lastiger is om op te zetten en dat je direct een configuratie moet opzetten voor het gebruik.

Met de extensie lijkt dit niet het geval, met 2 klikken op de muis is ESLint globaal als extensie geïnstalleerd en is er een preset configuratie aanwezig die vrij goed lijkt te werken. Een beetje Out-Of-The-Box.

#### Module ESLint
```
npm init @eslint/config
```
Dit installeer ESLint als een dev dependency

Na deze initialization krijg je in de terminal direct een soort survey.
een paar van deze vragen zijn onder andere:
- Runt je applicatie op de browser of op node
- Gebruik je enige framework? (Vue, react etc.)
- Check alleen voor syntax of check voor syntaxes en problemen.

#### Extensie ESLint

![eslintg](https://user-images.githubusercontent.com/60386159/225715631-93225095-43de-425a-9f97-89a6c45c3311.png)

De extensie van ESLint installeert zich globaal en is plug en play, zou je het willen configureren kan het ook, maar de standaard configuratie is voor mijn geval al voldoende.


