# Client-side Component

## Wat is een Client-side Component?

Een Client-side component is zoals de naam zegt een component op de client zijn kant. Dat betekent dus dat het lokaal bij de gebruiker is, maar waarom zouden we dit gebruiken?

Client-side componenten hebben hun voor en nadelen, er zijn goede en slechte use cases hier voor.
Web-API's zijn zo ver ik kan vinden allemaal client-sided.

Goede use cases:
- Animatie afspelen
- Locatie vragen
- Microfoon horen
- Camera zien
- EventListeners

Slechte use cases:
- Alle data inladen van de server en op de component laten filteren, zo ben je heel wat tijd kwijt en neemt het meer performance van de gebruiker zijn kant.
- Wachtwoorden en of prive data uploaden

## JavaScript

We geven de gebruiker een verbeterde gebruikers ervaring door hem/haar te waarschuwen dat je een chat opent en wilt bevestigen dat de ander het kan zien.

![image](https://user-images.githubusercontent.com/60386159/225811176-b55242c6-3117-4915-993e-3d069a9e3dc2.png)

We doen dit door een onclick methode te gebruiken die door de client-side javascript wordt weergegeven. Zou de JavaScript uitstaan, dan hebben we alsnog een fallback, de href is namelijk nogsteeds /chat, dit zou betekenen dat de gebruiker direct doorgeleid zou worden naar de pagina. Dus de functie doet het, maar zonder waarschuwing.

![image](https://user-images.githubusercontent.com/60386159/225820323-740b2448-f94f-4987-8442-499e1d1e5bdd.png)


## CSS

Met CSS en EJS enhancen we de responsiveness van de navbar:

![image](https://user-images.githubusercontent.com/60386159/225820139-1861165a-fd42-4ce7-b1a7-8ff88fee4c1e.png)

Als de value in de routing active is op de pagina, dan krijgt de CSS een class genaamd .active

Server.js routing:

![image](https://user-images.githubusercontent.com/60386159/225820453-4267d2d3-59db-42f7-b5db-47031347fde6.png)

We geven hier de key active de value active, wanneer de link dus /liked is (wat de liked profielen pagina is) geeft hij deze value mee

CSS class .active & .inactive:

![image](https://user-images.githubusercontent.com/60386159/225820702-4fbc345b-f916-4a16-afd1-4456c3ec8703.png)

Hiermee geven een andere kleur aan voor de active class.

Before:

![image](https://user-images.githubusercontent.com/60386159/225820858-d15fc088-6a3a-4575-8a4e-9ba3e6fa64fe.png)

After:

![image](https://user-images.githubusercontent.com/60386159/225820806-cc79d75f-b454-4af0-a1eb-a1b83e5f5d5a.png)

Zo weet de gebruiker veel duidelijker op welke pagina hij zich bevindt.

