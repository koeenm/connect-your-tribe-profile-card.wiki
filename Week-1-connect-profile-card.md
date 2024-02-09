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

# Integreren

https://vivacious-tan-rhinoceros.cyclic.app/

Ik heb via cyclic mijn website online gezet. Eerst hadden we de site alleen lokaal aan de praat, maar door middel van cyclic kan je je website online zetten.