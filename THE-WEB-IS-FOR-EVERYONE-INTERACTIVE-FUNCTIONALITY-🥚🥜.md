# Anayleren🔦

**Opdracht:**
Ontwerp en bouw voor een opdrachtgever een interactieve toepassing die voor iedereen toegankelijk is.

**DOEL opdracht:**
Je leert hoe je een interactieve functionalteit kan ontwerpen en maken met behulp van Progressive Enhancement zodat het voor iedereen toegankelijk is.

>Userstory #23 Als ouder wil ik een overzicht zien van alle voedingssupplement producten, zodat ik kan achterhalen of er een geschikt product voor mijn Vini Mini bij zit.

In deze sprint gaan we gegevens toevoegen in de API doormiddel van een formulier gebruiken met method="post" om het te kunnen posten.
De toegevoegde gegevens kan je daarna weergeven op je website.

De API bevat notities data dat je kan je toepassen als je al in de vorige sprints voor de opdrachtgever agenda heb gemaakt het leek mij leuk omdat ik geen agenda heb gemaakt inplaats van notities te maken reviews te maken zodat je als gebruiker een review kan schrijven over Vini Mini.

# Ontwerpen 🎨

**Na schetsen heb ik een Wireflow gemaakt.**

<img width="765" alt="Schermafbeelding 2023-03-20 om 20 30 56" src="https://user-images.githubusercontent.com/112856019/226561595-a4ba5ee1-164e-4cc1-a908-c739b4d3ad9e.png">

Uiteindelijk heb ik mijn schets niet gebouwd.

Ik had de idee inplaats van notities maken reviews te maken dan kunnen gebruikers reviews schrijven, en dat heb ik ook uiteindelijk gemaakt.

<img width="558" alt="Schermafbeelding 2023-04-06 om 09 18 04" src="https://user-images.githubusercontent.com/112856019/230303127-e9c96db9-c95f-4023-9b29-ed92ebf51436.png">



<img width="528" alt="Schermafbeelding 2023-04-05 om 22 13 57" src="https://user-images.githubusercontent.com/112856019/230199292-ac7a0198-be6a-42a3-a85f-2d6c6f2aceb9.png">



**Control flow**

Zo ziet de control flow van mijn website eruit.

<img width="767" alt="Schermafbeelding 2023-04-06 om 09 16 55" src="https://user-images.githubusercontent.com/112856019/230302879-832f88f0-594d-4b48-badb-fa683af876af.png">

# Bouwen 👩🏾‍💻
>"Je gaat een server-side website bouwen met Node/Express/EJS gebaseerd op een REST API met JSON. Installeer de Node ontwikkelomgeving en installeer de packages die je nodig hebt. Maak de files en folders aan die je nodig hebt op de Node server."

Voor dit project heb ik gebruik gemaakt van node en express. Hiervoor heb ik met de terminal in Visual Studio Code een aantal commando's voor gebruikt voor het initialiseren npm init, installeren npm install en testen npm start. 

Ik begon eerst met de Api te halen van Vini Mini en de notitie data.
Ik heb een route gemaakt voor de categorie, producten en notities.

```node
// route categorie en notities
server.get('/', (request, response) => {
    let categoriesUrl = url + '/categories';
    let productenUrl = url + '/producten';

    fetchJson(categoriesUrl).then((data1) => {
        const baseUrl = 'https://api.vinimini.fdnd.nl/api/v1/';
        const pepijnId = 'notities?id=clemozv3c3eod0bunahh71sx7';
        const url = `${baseUrl}${pepijnId}`;

        fetchJson(url).then((data2) => {
            response.render('index', { categories: data1.categories, notities: data2.notities });
        });
    });
});
```
In mijn index.ejs heb ik een form gemaakt en doormiddel van methode=post kon ik posten en in de terminal kon ik zien of het posten goed ging.

```ejs
  <!--review form-->
  <form class="form-notities" action="/" method="post">
```

**Terminal post succes**

<img width="531" alt="Schermafbeelding 2023-04-05 om 21 57 17" src="https://user-images.githubusercontent.com/112856019/230193495-a5f2d345-78e9-4b39-9b64-cf6b187c3310.png">

**Comments Node.js (server-side)**

```node
// Link naar de api van vini mini
const url = 'https://api.vinimini.fdnd.nl/api/v1';
const data = await fetch(url)
    .then((response) => response.json())
    .catch((error) => error);
``


Onderaan de pagina in mijn JS bestand heb ik het de functie **postJson** gedefinieerd:

```node

export async function postJson(url, body) {
    return await fetch(url, {
        method: 'post',
        body: JSON.stringify(body),
        headers: { 'Content-Type': 'application/json' },
    })
        .then((response) => response.json())
        .catch((error) => error);
}
```

**Stringify** houdt in dat de data naar een string word omgezet. Fetch is een ingebouwde JavaScript functie. Met fetch kan je gegevens van een server ophalen en verzenden. Met fetch kan je http verzoeken doen.

Ik heb een **.gitignore** toegevoegd zodat de map `.env `en `node_modules` niet mee worden gepusht.
```node
node_modules
.env
```
Als laatste heb ik mijn website aangepast aan de huisstijl van Vini Mini ik blijf wel nog hun kleuren gebruiken ookal zijn ze niet toegankelijk maar zo kunnen de opdrachtgever nog wel de website herkennen.

# Integreren 🖊️

>Mijn website staat live op Cyclic:

https://glamorous-crow-uniform.cyclic.app/

<img width="476" alt="Schermafbeelding 2023-04-02 om 22 00 46" src="https://user-images.githubusercontent.com/112856019/229376113-75eba551-8164-492f-8fa8-7c18c2993a89.png">


# Testen 🧪

Ik heb een lighthouse test gedaan de resultaat was 93%. De kleuren van Vini Mini zijn niet accessibel daarom was de resultaat niet 100%.

<img width="509" alt="Schermafbeelding 2023-04-02 om 21 50 59" src="https://user-images.githubusercontent.com/112856019/229375687-4cbbce2b-b694-4d42-b3ae-26ffd7472f13.png">


# Testing on devices⚙️👩🏽‍💻
**laptop HP**
Microsoft Edge Versie 111.0.1661.54 (Officiële build) (64-bits)🌐

<img width="503" alt="Schermafbeelding 2023-04-06 om 16 10 04" src="https://user-images.githubusercontent.com/112856019/230403116-e9b8f13d-cbcc-44c2-9497-6e7e29b4e521.png">

**Ipod touch**
Safari🌐

<img width="294" alt="Schermafbeelding 2023-04-06 om 16 12 24" src="https://user-images.githubusercontent.com/112856019/230403765-dce79b8f-e2a2-4ad3-9d04-688ebdc68d8b.png">

**Huawei p20 lite**
DuckDuckGo🌐

<img width="289" alt="Schermafbeelding 2023-04-06 om 16 11 21" src="https://user-images.githubusercontent.com/112856019/230403426-91f7768c-e839-41df-9a50-d72c5b38ce97.png">


# Not Done⚙️

* Mijn website is ook niet responsive.

* Ik heb geen JS toegepast omdat dat niet hoefde in wat ik wou maken maar voor Progressive Enhancement kon ik het wel toepassen en kijken of mijn website het nog doet als ik JS disable ging testen.

### PE toepassingen die ik kon maken:

1. <noscript>-element is een html element dat wordt gebruikt om inhoud weer te geven die wordt weergegeven wanneer JavaScript is uitgeschakeld of niet wordt ondersteund in de browser van de gebruiker. 
Nadeel van <noscript> is dat het <noscript>-element geen interactieve functionaliteit kan bieden. Het wordt alleen gebruikt om alternatieve inhoud weer te geven voor situaties waarin JavaScript niet beschikbaar is.

2. body.js-enabled kan je toepassen in de body om aan te geven of JavaScript is ingeschakeld. Hierdoor kun je verschillende stijlen toepassen op elementen binnen de body, afhankelijk van de aanwezigheid van de "js-enabled" class doormiddel van display: block en display:none.