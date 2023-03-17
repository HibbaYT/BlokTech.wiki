# Wat is Progressive Enhancement?

De naam vertaalt vanuit het engels betekent progressieve verbetering(en).

Stel je voor je hebt een taart:

![image](https://user-images.githubusercontent.com/60386159/225809314-672d82e2-7f8f-4c10-8432-c826c807ac6a.png)
[bron](https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care)

De cake zelf bevat wat smaak en de juiste ingrediënten. Cake is nogsteeds cake zonder of met een laagje vulling en kersen er op.
Het laagje vulling er op biedt wat extra smaak en laat de cake er leuk gedecoreerd uit zien.
Het kersje op de taart maakt het af, zowel voor de uiterlijk als voor de smaak.

- Nu is de Cake = **HTML**
- de vulling = **CSS**
- en de kersen = **JavaScript**

Wat we in programmeertaal hiermee proberen uit te leggen is dat de HTML nogsteeds de basis blijft en de functies het horen te doen zonder CSS en JavaScript.

CSS decoreert de HTML maar voegt niet veel toe aan de functie anders dan styling.

De client-side JavaScript zorgt voor kleine verbeteringen voor de functie.

# Mijn progressive enhancement

## HTML (cake/basis)

![image](https://user-images.githubusercontent.com/60386159/225810240-c090f916-d699-48d5-802f-95005e3b5579.png)

De HTML elementen zitten in de pagina, maar zijn veelste groot doordat er geen CSS wordt gebruikt.
De pagina is bruikbaar en de functies doen het, maar er is veel scroll werk en een nare gebruikers ervaring

## HTML + CSS (cake/basis + vulling/styling)

![image](https://user-images.githubusercontent.com/60386159/225810452-d31bd997-439a-4482-9ec2-e6de0502f9ee.png)

De web applicatie is nu veel overzichtelijker en makkelijker te gebruiken, de functies werken volledig en alles zit op zijn plaats.

Als de gebruiker nu op de chat icoon zou klikken, om een chat te starten met diegene is er geen waarschuwing, de gebruiker wordt direct geleid naar het openen van een chat met het profiel. Dit is onhandig aangezien conceptueel gezien het andere profiel zou kunnen zien dat we een chat starten

### HTML + CSS + JavaScript (cake/basis + vulling/styling + kersen/client-sided js)

![pe](https://user-images.githubusercontent.com/60386159/225810764-648b03de-9890-4d13-a8b3-e81f7ca05898.png)

Hier verbeteren we de functie, met als kers op de taart. We geven de gebruiker een verbeterde gebruikers ervaring door hem/haar te waarschuwen dat je een chat opent en wilt bevestigen dat de ander het kan zien.

![image](https://user-images.githubusercontent.com/60386159/225811176-b55242c6-3117-4915-993e-3d069a9e3dc2.png)

We doen dit door een onclick methode te gebruiken die door de client-side javascript wordt weergegeven. Zou de JavaScript uitstaan, dan hebben we alsnog een fallback, de href is namelijk nogsteeds /chat, dit zou betekenen dat de gebruiker direct doorgeleid zou worden naar de pagina. Dus de functie doet het, maar zonder waarschuwing.

## Blank state

![image](https://user-images.githubusercontent.com/60386159/225811557-a3253083-b98e-48c9-99a5-9ba3971e13db.png)

Als de lijst leeg is met liked profiles, dan gaat de web applicatie over naar een blank state. Hij laat hier conditioneel een extra p element zien. Dit is hoe we het doen:

![image](https://user-images.githubusercontent.com/60386159/225811659-571e04b7-02c6-481e-917b-f5151f44cd4a.png)

`<% if (likesList.length === 0) { %>` we controleren met deze line of er nog items in de variabele zitten. als deze dus gelijk zou staan aan 0, dan zou de actie uitgevoerd worden omdat het een **if** statement is.

`<% } else { %>` duidt aan dat als de lengte meer is dan 1, de volgende actie zou uitgevoerd moeten worden, wat in ons geval de table laten zien is.



