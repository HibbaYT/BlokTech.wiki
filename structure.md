# Application Structure

![Flow1](https://user-images.githubusercontent.com/60386159/225794430-12994852-babd-4a4b-b943-6c31611f5b3a.png)

Hierboven zie je de flow van mijn applicatie, ik heb met groen de highlights tussen stappen gemarkeerd.

## Hoe werkt de app aan de achterkant?

Omdat we rekening moeten houden met disabled JavaScript moeten de profielen likebaar zijn via de server kant. De feature moet dus server-sided zijn. In de GIT history kunt u zien dat we het vanuit de client-side hebben verplaatst naar de server-side, doormiddel van de het adres balk als een API te gebruiken om de database te updaten.


## Profiel liken

We sturen de gebruiker door naar de link /liked/:id

![likeid](https://user-images.githubusercontent.com/60386159/225795640-2d705a7a-8bd7-4c1d-be8e-1e419e120ce2.png)

Zoals je kan zien halen we direct de id van de user op en veranderen we de key liked zijn value van false naar true.
Daarna redirecten we hem terug naar de normale /liked pagina, dan refresht de pagina zonder dat we een AJAX hoeven te implementeren.

## Profiel unliken

Hetzelfde geld hier ook voor een profiel unliken:

![unlikeid](https://user-images.githubusercontent.com/60386159/225795983-6d36b4d5-7459-4109-9d79-c1e305823e14.png)

Hier zijn de values dus omgedraait, van true naar false.

# Routing

Dit is de routing naar de index pagina, ik wilde dit nog even laten zien omdat hier een interessant stukje code bij komt kijken.

![index](https://user-images.githubusercontent.com/60386159/225796417-eefd5cd8-d3a1-43a9-869b-e041af1ca44f.png)

Zoals je ziet maken we een `const active` aan, in dit geval noemen we hem home.
Ik heb deze value home genoemd omdat ik geen conflict wil met de /index route en de index pagina, hierdoor was ik geneigd om het home te noemen.

De variabele active gebruik ik om de footer bij te houden.
Zo is de footer met server-sided javascript responsive maken.

![image](https://user-images.githubusercontent.com/60386159/225796944-530fa8ac-4a2a-42e0-8ab3-b733899826f0.png)

De `<%= active === 'liked' ? 'active' : 'inactive' %>`

hier geven we met **EJS ** aan om de CSS class "active" te geven op basis van of de variabele in de server.js active is.
Op basis van de .active in de CSS wordt dus de achtergrond van de footer/navbar responsief gemaakt zodat de gebruiker weet op welke pagina hij zich bevindt.

![image](https://user-images.githubusercontent.com/60386159/225797478-cf1b4239-c83f-47ea-a04a-3dece51c2e1f.png)

## Filteren

We moeten natuurlijk de profielen die worden weergegeven filteren omdat we niet dubbel profielen willen zien die we al geliked hebben, we doen dit door in de server.js (server-side) tijdens het ophalen van de profielen de filter al er op te zetten.

```const likes = await Profile.find({ liked: false, });```

Door alleen de `liked: false` als parameter toe te voegen zien we alleen de profielen die nog niet zijn geliked.
Dezelfde logica geld voor de liked profielen pagina.

![image](https://user-images.githubusercontent.com/60386159/225798194-9a953119-6352-4009-b56d-268a95adb52c.png)

## 404 Error

![image](https://user-images.githubusercontent.com/60386159/225798891-ee64e52e-7d9b-4ff7-a375-c18a72169bbd.png)

Voor de 404 routing heb ik niet een catch feature gemaakt om te kijken of de link bestaat, dit werd er in de les gedaan.
Ik heb de status van de connectie gebruikt om de 404.ejs te renderen. Zo is dit een stuk sneller en korter geschreven.






