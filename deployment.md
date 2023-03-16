# Deployment

## Wat zijn de opties?

### Vercel
Vercel lijkt op een goed onderhouden service, het biedt wel 30 verschillende frameworks voor front end en lijkt de Go-to optie. Ze bieden een "serverless architecture" aan, dat betekent dat je alleen betaalt wanneer de resources van vercel wordt gebruikt. Dit is kosteneffectief voor beginnende developers of developers met een budget.

![vercel](https://user-images.githubusercontent.com/60386159/225721503-b75df223-a2e1-4f2f-97ab-df13f15c3e09.png)

Wat heel verwarrend is is het opzetten van vercel. Ze proberen te marketen als gebruikersvriendelijk, maar ik vond het zelf heel verwarrend en frustrerend. Zo was dit de eerste scherm die ik zag toen ik mijn project wilde deployen:

![vercelscreen](https://user-images.githubusercontent.com/60386159/225722354-3e066e0b-db21-45fe-a83f-6c89612471b7.png)

Als ik hier naar kijk heb ik geen idee wat mijn environment variables zijn, of waarom er ineens yarn wordt opgenoemd. Ook stond JavaScript niet onder de lijst met frameworks en werd het automatisch op "other" gezet, wat mij onzeker maakte.

### Heroku

Heroku is net als Vercel een cloudplatform om web app's te hosten. Heroku richt zich meer richting **Node.js**, Python en Ruby.
Het verschil tussen de twee is dat vercel vooral gefocust is op nieuwe frameworks en moderne webapps, Heroku is in tegen deel meer gefocust op een bredere ondersteuning van talen en frameworks, niet alleen nieuw, maar ook wat ouder. 

Heroku heeft een andere betaal manier. Bij heroku betaal je meer naarmate je applicatie groeit en je meer resources nodig hebt. Vercel hanteert meer een betaal per gebruik model.

![heroku](https://user-images.githubusercontent.com/60386159/225725521-6ec33cf1-606c-44fe-8599-7ac92b25fb86.png)

### Netlify

Ik heb al eerder gewerkt met Netlify om projecten voor school te hosten.
Het grootste verschil tussen Netlify en Heroku is dat Netlify vooral gefocust is op statische webpagina hosting en Heroku op dynamische, zo bied Heroku een veel groter selectie van talen en frameworks die gebruikt kunnen worden.
Netlify is vooral voor kleine projecten en biedt een gratis hosting aan waardoor de optie aantrekkelijk is. Maar in ons geval is dit niet wat we zoeken.

![netlify](https://user-images.githubusercontent.com/60386159/225726517-efd7de8a-5bde-4bf0-8931-a28198d88d4a.png)
