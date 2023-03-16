# ❓ Waarom?
Je kent het wel, je bent bezig met een stukje code en voegt wat nieuwe regels toe, ineens doet je hele applicatie het niet meer.
Hiervoor is er een systeem bedacht, namelijk versie beheer. Dit zijn back-ups die je terug kan draaien zodra het nodig is.

# 🖥 Welke systeem?

Voor versiebeheer systemen zijn er een aantal die naast GIT nog gebruikt worden, hieronder vergelijk ik ze tegenover GIT.

## [Subversion](https://subversion.apache.org/)
Subversion ook wel SVN genoemd, heeft een centrale versiebeheersysteem systeem. GIT heeft dit niet. Het grootste probleem van een centrale versiebeheer is dat er veel problemen kunnen ontstaan als er meerdere programmeurs tegelijk aan dezelfde stuk code werken.

![Subversion](https://user-images.githubusercontent.com/60386159/225596405-da559812-701f-4b79-b108-21187493b57a.png)


## [Mercurial](https://www.mercurial-scm.org/)
Dit is wel een gedistribueerd versiebeheer systeem, dus het is te vergelijken met GIT, veel van de functies komen ook overeen met elkaar. Mercurial is een sterke alternatief, het biedt net als GIT de functie om offline verder te kunnen werken.

Het grootste nadeel van een competitie markt is dat populariteit een rol speelt. Mercurial is zeker geen slechte keuze maar doordat GIT de grootste is, is er een gebrek aan community-ondersteuning en zijn er minder tooling opties.

![Mercurial](https://user-images.githubusercontent.com/60386159/225596640-7e524806-c011-42c8-a5c1-dce0cb908b7d.png)

## [CVS](https://www.gnu.org/software/trans-coord/manual/cvs/cvs.html)
Vroeger was Concurrent Versions System een populaire systeem om te gebruiken, dit lijkt vervangen te zijn door GIT. Het biedt niet dezelfde functionaliteiten en lijkt verouderd te zijn, ook wordt het niet zo actief meer onderhouden.

CVS is in mijn ogen vervangen door GIT

![CVS](https://user-images.githubusercontent.com/60386159/225596855-a3c2d738-7f3f-4651-820c-4d1dc4b9248a.png)

## [GIT](https://git-scm.com/)

Hier is de winnaar dan, GIT, maar waarom?
GIT biedt veel functies aan die de alternatieven niet hebben, het heeft goede en uitgebreide documentatie en er zijn talloze integraties met andere tools. GIT is daarnaast ook gratis, waar sommige alternatieven een licentie vragen. Het ziet er modern en aantrekkelijk uit, en het blijkt al de meeste harten veroverd te hebben door de populariteit en functionaliteiten die GIT aanbied. Met GIT kan je branches en repositories maken waardoor het een beter structuur heeft en het makkelijker maakt om in grote teams te werken.

![GIT](https://user-images.githubusercontent.com/60386159/225597199-45b26af6-c1f0-455a-9e81-e3be06247d17.png)


# 🦾 CLI VS GUI

GIT kan je vanuit meerdere manieren gebruiken, een CLI (command line interface) of een GUI (graphic user interface). Welke je gebruikt maakt niet super veel uit, maar je moet de logica wel begrijpen.

Dit is hoe GIT Bash er uit ziet (CLI):
![cli](https://user-images.githubusercontent.com/60386159/225628296-33cb3c19-94bd-4ba8-b8ed-04379605dfe7.png)

Dit is hoe Github Desktop er uit ziet (GUI):
![gui](https://user-images.githubusercontent.com/60386159/225629565-10827d6d-e6a2-4bd6-9409-9decca6f4dca.png)

## Hoe heb ik het gebruikt?

Ik wilde de logica goed begrijpen, dat is waarom ik voor de eerste 3 weken alleen de CLI heb gebruikt, omdat de GUI het te makkelijk lijkt te maken en het proces niet zo goed wordt begrepen door de GUI gebruikers.

# Commando's

Om iets te uploaden naar GIT:
1. Voeg de bestanden toe aan GIT
Dit kan worden gedaan met de volgende commando
```
git add .
```
**_NOTE_** De "." betekent alle files in de huidige directory, je kan ook enkele files toevoegen

2. Committen
```
git commit -m "message"
```
Hiermee commit je de nieuwe toegevoegde bestanden/updates naar de staging

3. Pushen
Heb je in de staging gecheckt of alles prima is?
Je kan dan de commit pushen naar GIT
```
git push
```

**_NOTE_** Handige andere commando's zijn
```
git status
```
Dit laat zien wat de status is van je nieuwe omgeving vergeleken met de oude push

```
git revert
```
Heb je toch iets verkeerds gedaan en wil je terug naar de backup? dan kan dat met dit commando.

```
git remote
```
Hiermee kan je de origin link veranderen