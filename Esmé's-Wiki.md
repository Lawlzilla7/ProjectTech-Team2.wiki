# Specialisatie - Backend

Aangezien alles niet lukte heb ik besloten opnieuw te beginnen en alles rustiger en uitgebreider te doen. Door het te herhalen en rustiger te doen is het uiteindelijk beter gelukt de server te bouwen en ermee te werken. 

## Week 1
### Herhalen en JSON
In de eerste week hebben we voornamelijk JavaScript herhaald en opgefrist. Dit ging erg goed en de kennis was er nog wel. 
Deze week hebben we ook kennis gemaakt met JSON. 

<details>
<summary>JSON</summary
JSON wordt vaak gebruikt bij het uitwisselen van gegevens tussen een server en een webapplicatie. API's (Application Programming Interfaces) sturen vaak gegevens terug in JSON-formaat, en ontwikkelaars kunnen deze gegevens eenvoudig omzetten naar JavaScript-objecten.

In JavaScript kan een JSON-string worden omgezet naar een JavaScript-object met `JSON.parse()`. Omgekeerd kan een JavaScript-object worden omgezet naar een JSON-string met `JSON.stringify()`.

// JSON naar JavaScript-object
const jsonString = '{"naam": "John", "leeftijd": 25}';
const javascriptObject = JSON.parse(jsonString);

// JavaScript-object naar JSON
const userObject = { naam: "Alice", leeftijd: 30 };
const jsonStringFromObject = JSON.stringify(userObject);

Daarnaast hebben we eerste opdrachten gemaakt om een asynchrone functie op te halen met Fetch.
</details>

## Week 2
### Installeren en testen
<details>
<summary>Tabbed Postman</summary>
We zijn begonnen met node.js en NVM installeren. Daarna zijn we begonnen met het leren kennen van een API.
Hierbij hebben we gebruik gemaakt van de Chrome extensie 'tabbed postman'. Met deze extensie ben ik aan de slag gegaan en heb ik een aantal requests gedaan, in dit geval GET en PATCH. Hierbij heb ik de [tutorial](https://www.youtube.com/watch?v=MpDuQBQfJZM) van Ivo gevolgd. 

<img width="341" alt="tabbedpostman" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/5df76cd5-bc7d-453d-b9dd-abbf1e0f697f">
</details>

<details>
<summary>Templating Engine</summary>
### Templating Engine
Ik heb voor het eerst kennis gemaakt met EJS. Hierbij heb ik een aantal routes en views aangemaakt en heb ik de basis gemaakt voor het project.
<img width="385" alt="basisopzet" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/f3310386-9ac5-400b-8198-96de0fdb98dc">
<img width="464" alt="aboutejs" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/38b479ff-a6a7-4e7a-a968-14ed6b99d724">

Ik heb al een kleine basis met Svelte, waardoor ik dit wel snel begreep. Door 
<head>
  <%- include('../partials/head'); %>
</head>
<body class="container"> 
toe te voegen hoef je straks bij eventuele aanpassingen deze alleen maar te doen op de 'head.ejs' in je partials, waardoor je dit dus niet bij 20 pagina's 20x hoeft aan te passen. 
</details>

## Week 4
<details>
<summary>API bouwen</summary>
Nu ik alle theorie redelijk begrijp ben ik begonnen met het maken van de API. De frontenders zijn al best een eind met het ontwerp. Dat in combinatie met mijn eigen kennis willen verbreden, heb ik ervoor gekozen om de API zelf te bouwen. Hiervoor heb ik in MongoDB een database aangemaakt met verschillende collections. De collections heb ik opgedeeld in de verschillende types, SUV, Hatchback en Comfort. 
<img width="267" alt="database" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/895be618-ac9d-44af-b28b-52e113f63345">
<img width="376" alt="api-suv" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/0cd21779-1973-41c7-874f-99b8fcff6e66">

Voor elk type wil ik er 18 uitwerken, zodat er in ieder geval meerder opties naar boven komen bij het filteren door een gebruiker.
</details>

<details>
<summary>API in de database</summary>
De API is af. Van verschillende auto's (merken) zijn er nu verschillende eigenschappen in de API. Iedere auto heeft 10 specificaties waar straks op gezocht en gefilterd kan worden. Zie het voorbeeld van 1 auto hieronder:

    {
        "prijs": 30000,
        "merk": "Citroen",
        "type": "personenauto",
        "brandstof": "benzine",
        "Bouwjaar": 2019,
        "kilometers": 15000,
        "kleur": "rood",
        "carrosserie": "hatchback",
        "velgen": "sport",
        "afbeelding":"/citroen-2019-hatchback-rod"
    },

Hiervan heb ik er dus een aantal uitgewerkt. 
</details>

<details>
<summary>Filteren</summary>
## De basis van het filteren

Voor het filteren heb ik nieuwe code geschreven. 
In de URL kun je nu filteren. Je kunt dus in de URL nu zoeken naar bepaalde specificaties, de specificaties die je invult geven vervolgens het passende resultaat. Als je onderstaande opbouw gebruikt kun je dus nu verschillende auto's filteren. 

            return { [value]: req.protocol + '://' + req.get('host') + `/api/auto?${req.params.veldnaam}=${value}` }

## Filteren werkend maken
Om het filteren werkend te maken in onze applicatie is het nu van belang om het filteren te koppelen aan de knoppen die ingedrukt worden door de gebruiker.
</details>

<details>
<summary>Afbeeldingen</summary>
Ik heb voor alle auto's een waarde 'afbeelding' aangemaakt en deze een naam gegeven. Nu heb ik allemaal afbeeldingen opgeslagen. Het volgende punt is dus om de afbeelding te laten tonen als je filtert op bepaalde eigenschappen. 
</details>

## Week 5
<details>
<summary>Sorteren</summary>
Om de filteren heb ik nu alles goed staan. Ik ga nu het sorteren toevoegen. Ik heb code toegevoegd om te sorteren doormiddel van de 'sort' functie van MongoDB. 
Ik heb hiervoor deze code toegevoegd:

    let sorteren = {};
    if (req.query.sort) {
        const sorteerVeld = req.query.sort.startsWith('-') ? req.query.sort.slice(1) : req.query.sort;
        const sorteerVolgorde = req.query.sort.startsWith('-') ? -1 : 1;
        sorteren[sorteerVeld] = sorteerVolgorde;
        delete req.query.sort;
    }

Waarbij - betekent dat je aflopend zoekt, en zonder - zoek je op oplopend. Als ik vervolgens in de zoekbalk (hetzelfde als met filteren) zoek op http://localhost:8000/api/auto?sort=prijs, krijg ik geen resultaten. Dit werkt dus nog niet helemaal. 

Ik open de API in Tabbed Postman zodat ik makkelijk mijn resultaat te zien krijg. Ook hier werkt het filteren nog steeds goed. In Tabbed Postman krijg ik geen resultaat te zien als ik sort=prijs doe. 
<img width="550" alt="Scherm­afbeelding 2024-03-28 om 10 08 05" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/65f75686-ef0e-432f-b796-7295ea245a4e">

</details>

<details>
<summary>Volledige lijst API</summary>
Ik wil eerst de volledige lijst naar voren krijgen inclusief afbeeldingen.
Met deze code:
<main>
    <h2> Autos:</h2>
    <% if(auto[0]){
        for (auto of auto) { %>
            <ul> 
                <li>
                    <%= auto.merk %> 
                    <%= auto.afbeelding %>
                </li>
            </ul>
        <% } %>
               
    <% } else {%>  
        <p>No auto found &#128531;</p>
    <% } %>

</main>

Kreeg ik dit resultaat. Hij pakt dus wel de informatie uit de API maar de afbeelding laadt nog niet. 

<img width="487" alt="Scherm­afbeelding 2024-03-28 om 12 03 04" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/58c218d8-e0bd-450c-9cd8-8a27b3b2507f">

Toen heb ik de code aangepast naar dit:

    <h2> Autos:</h2>
    <% if(auto[0]){
        for (auto of auto) { %>
            <ul> 
                <li>
                    <%= auto.merk %> 
                    < - img src="./images/auto/<%= auto.afbeelding %>">
                </li>
                
            </ul>
        <% } %>
               
    <% } else {%>  
        <p>No auto found &#128531;</p>
    <% } %>

Waarbij ik dit als resultaat kreeg:

<img width="247" alt="Scherm­afbeelding 2024-03-28 om 11 59 35" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/7827a74c-e1f2-44aa-a4e2-c41ad5854c63">
Het lijkt erop dat het pad nog niet helemaal klopt naar de afbeeldingen waardoor ze niet geladen worden. 

Deze melding is te zien in de terminal waarbij ik er dus achter kwam dat het pad niet leek te kloppen.

<img width="508" alt="Scherm­afbeelding 2024-03-28 om 12 07 27" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/eccfd280-e03d-475e-ab5d-1a6750b6ca49">

Uiteindelijk bleek dat alle plaatjes opgeslagen waren als .jpeg maar dat niet in de padnaam stond. Stom probleem maar gelukkig wel opgelost nu. Ik krijg nu de namen en de afbeeldingen te zien. Nu moet ik dus nog alle andere eigenschappen toevoegen zodat dit ook te zien is in de resultaten.

<img width="1359" alt="Scherm­afbeelding 2024-03-28 om 14 12 13" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/0f6ee9d7-8f74-452c-ae4c-f118cd057cd9">
</details>


<details>
<summary>Samenvoegen met Frontend Furkan</summary>
Bij het samenvoegen lijkt de CSS niet ingeladen te worden. 

<img width="712" alt="Scherm­afbeelding 2024-03-28 om 16 10 45" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/112951041/f3d67242-b0ae-4f4e-a896-8ba7d2b6c670">

Ik heb wel dezelfde inhoud van de <head> gebruikt als in results.html. Als ik de <link> verander van     <link href="styling/style.css" rel="stylesheet">
 naar      <link href="styles/style.css" rel="stylesheet">
werkt het wel en krijg ik de juiste opmaak te zien. Voor deze pagina heb ik (tijdelijk) een nieuwe partial aangemaakt 'header-resultaten.ejs' die ik invoeg door middel van 

header
    <%- include('../partials/header-resultaten'); %> 
/header

Het volgende probleem waar ik tegenaan loop is het bereiken van de resultaten pagina. De knop 
      <button class="OpslaanKnop" onclick="ClickFunction()">Opslaan</button>
Leidt namelijk nergens heen en ook de functie kan ik niet vinden. 

Ik heb daarom een functie aangemaakt en de button aangepast naar     

<button class="OpslaanKnop" onclick="navigateToResults()">Opslaan</button>
function navigateToResults() {
    window.location.href = '/resultaten'; // Navigeer naar de 'results' pagina
}
</details

<details>
<summary> Resultaten laden </summary>
Op de build pagina kiest de gebruiker verschillende opties, namelijk: velgen, body en kleur. Deze gekozen gegevens moeten worden doorgegeven aan de resultaten pagina om op die manier de juiste zoek resultaten te geven. 

Hiervoor maak ik een asynchrone functie aan in server.js.
Met Fetch wil ik gegevens van de server ophalen en verzenden. De gegevens worden gehaald uit de API. Eerder had ik door te zoeken in de search bar geregeld dat je de juiste filter resultaten krijgt, bijvoorbeeld door http://localhost:8000/api/auto/?velgen=sport&kleur=blauw&carrosserie=coupe in te voeren. Dus met (fetch(`/api/auto/${window.location.search}`) worden de resultaten waarop de gebruiker geselecteerd heeft opgehaald. window.location is een object dat informatie bevat over de huidige URL van de browser, dus die wordt opgehaald.

Ik heb een foutmelding ingesteld voor als de zoekresultaten niet werken, als het wel werkt worden de resultaten opgehaald uit de Json.         .then(result => {
            if (!result.ok) {
                alert('Helaas ging er iets mis bij het ophalen van het resultaat. Probeer het later nogmaals.')
            } else {
                return result.json()
            }
        })

Nog een foutmelding voor als de zoekresultaten niet kloppen.         if (autos.length === 0) {
                alert('Er zijn geen auto\'s gevonden die aan je zoekcriteria voldoen. Probeer het met andere zoekcriteria.')

In Furkan zijn HTML wordt de code getoond door middel van een ul met class 'searchResult':
   
Dus in mijn functie wil ik de zoekresultaten uit de API sturen naar de li 'searchResult'. 
                const searchResult = document.querySelector('ul.SearchResultList')

met .createElement maakt de javaScript iedere keer een nieuw list item toe. 
Vervolgens worden de volgende gegevens weergegeven: brandstof, bouwjaar en km stand van de gekozen opties. 
                    li.style.backgroundImage = `url(/images/auto/${auto.afbeelding})`
                    li.appendChild(document.createElement('h3')).textContent = auto.merk
                    li.appendChild(document.createElement('p')).textContent = `Brandstof: ${auto.brandstof}`
                    li.appendChild(document.createElement('p')).textContent = `Bouwjaar: ${auto.Bouwjaar}`
                    li.appendChild(document.createElement('p')).textContent = `KM Stand: ${auto.kilometers}`

</details>


<details>
<summary>Bronnen</summary>
routing -> https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes
.parse -> https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams
https://developer.mozilla.org/en-US/docs/Web/API/Window/alert
https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement
.length -> https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments/length
</details>

## Week 6
<details>
<summary></summary>
</details>
