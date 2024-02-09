# Inleiding

Op deze pagina beschrijf ik mijn werkproces van de eerste week uit sprint 7.

Als eerste kregen we een presentatie over node.js en hoe je data uit een database kan gebruiken om dit op je website te laten zien.

# Analyse

Om Node.js te beginnen te gebruiken moeten we een beetje begrijpen hoe het werkt. Via de terminal in VS Code typ je eerst `npm install` in. Dit installeert de Node Package Manager. Hierna kan je `npm start` schrijven om een server op te starten. Hiermee open je, in dit geval, het visitekaartje uit het voorbeeld van de college. Als alles werkt zet je de server weer uit door op `ctrl + c` te klikken. Door deze toetsen combinatie stop je alle huidige taken.

# Ontwerpen

# Bouwen

We gaan onze oude profile card uit sprint 1 koppelen. Ik heb mijn html en css in een ejs bestand gezet. 

#### Aanpak overzetten van jouw visitekaartje naar Node

<img width=600 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/bc9b36cd-dd4d-4221-9d86-fcc877444f10">

``` json

{"data":
{"id" : "17",
"name" : "Koen",
"prefix" : "",
"surname" : "Maij",
"role" : "member",
"nickname" : "",
"github_handle" : "koeenm",
"website" : "",
"bio" : "oh hey",
"avatar" : "",
"email" : "",
"phone_number" : "",
"squad_id" : "0",
"custom" : ""}}

```
Om gegevens te 'importeren' zodat ze dynamisch zijn, gebruik je een andere soort html code dan wanneer je normaal bijvoorbeeld een plaatje in de html zet:

``` html

<img src="<%= avatar %>" alt="profielfoto"> 

```

Op deze manier krijg ik, wanneer ik mijn eigen id in de server.js invul, mijn eigen gegevens, in dit geval plaatje.

``` js 

const { data } = await fetchJson('https://fdnd.directus.app/items/person/17')

```

Als ik nu een ander nummer neerzet achter de ` person/ `, dan worden de gegevens van die persoon met dat id getoond.

Kaartje met nieuwe html:

<img width=600 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/6cf62078-5d5b-477b-9a1f-bb084daf0e69">

Als ik nu Ryan's id invul ziet het kaartje er zo uit:

``` js
const { data } = await fetchJson('https://fdnd.directus.app/items/person/20')
```

<img width=600 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/fdc2b8c8-d2a9-491b-a294-e61a0e8d232e">


# Testen

Ik heb mijn website door de w3c validator gehaald, en daaruit heb ik geen op- of aanmerkingen gekregen:

<img width=600 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/d0edd568-611b-4be0-a73a-eda8a0f937cf">

Ook heb ik een Lighthouse test gedaan en heb ik daar een score van 100% gekregen:

<img width=600 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/aa36deb5-8ae3-4bf8-a5c7-a70a6484e374">

David, uit het tweede jaar, heeft een 1 op 1 code review voor me gedaan. Hij heeft daarbij gekeken naar hoe de data uit de api word gebruikt in het ejs file, of ik gebruik heb gemaakt van de include structuur met partials en hij heeft gekeken hoe de public folder word gebruikt met static files.

Hij kon niks aan merken en gaf me een compliment dat alles clean was. Hier heeft hij een issue over ingeschoten: 

<img width=600 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/770525e9-8918-4c41-9b41-fed932251052">

## Code meenemen van anderen

Bibek had een backdrop filter met blur gebruikt in zijn css, door die backdrop filter word het item waar dit opstaat 'doorzichtig':

``` css
backdrop-filter: blur(10px);
```

<img height=300 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/5052d44f-8124-492c-9d19-9c55b36b02f6">
<img height=300 src="https://github.com/koeenm/connect-your-tribe-profile-card/assets/144009715/9da41db5-bf22-41b0-83c3-d81ec5824206">

Het is bijna niet te zien maar toch een heel leuk detail vind ik

# Integreren

https://vivacious-tan-rhinoceros.cyclic.app/

Ik heb via cyclic mijn website online gezet. Eerst hadden we de site alleen lokaal aan de praat, maar door middel van cyclic kan je je website online zetten.