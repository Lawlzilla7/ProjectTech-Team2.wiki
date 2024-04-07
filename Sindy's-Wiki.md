# Procesverslag Project Tech Sindy

CMD 2024, Jaar 2 Blok 3

Auteur: Sindy de Jong (500895558)

Link naar: [Mijn oefen branche](https://github.com/Lawlzilla7/ProjectTech-Team2/tree/Sindy)

Link naar: [Mijn tweede branch binnen het GitHub project](https://github.com/Lawlzilla7/ProjectTech-Team2/tree/sindy_merged)

Datum: 11-04-2024



***


# Week 1

<details close>
  <summary> Doelen </summary>

- Les 1.1 [WG] JavaScript herhalen
  - Variabelen
  - Datatypen
  - Logica
  - Arrays

- Les 1.2 [WG] Git & GitHub basics leren
  - Github bestand opzetten en gezamenlijke repository aanmaken. Hierin een master branch en side branches.

- Les 1.3 [WG] JavaScript herhaling
  - Functies (parameters, return, arrow functies)
  - Objecten (dot & bracket notatie)
  - Loops
  - import and export

- Les 1.4 [WG] Uitleg over JSON krijgen
  - JSON-notatie & -bestanden
  - Fetch Web API & lokaal JSON bestand
  - Promise afhandelen met .then()
  - Fetch in Async functie met await

</details>

***

# Week 2

<details close>
  <summary> Doelen </summary>

- Les 2.1 [WG] Backend basis
  - Http request & response
  - Command line
  - NodeJS & NPM
  - Node modules
  - Data API

- Les 2.2 [WG] Frontend basis
  - API basics, empty & loading state
  - Keuze voor specialisatie maken (docenten inventariseren)

- Les 2.3 [WG] Concept eindopdracht & Verdieping Frontend
  - Verdieping frontend: Lijstjes (ListJS)
  - Back-enders richten de eerste versie van hun backend in

- Les 2.4 [WG] Concept eindopdracht & Verdieping Backend 
  - Verdieping kiezen en Teams indeling
  - Backend verdieping: Routes, static, templates
  - Front-enders gaan eerste opzet voor hun component maken

</details>

- Team gevormd: Team 2 (met Esmé, Yani, Furkan en Kenza)
- Specialisatie gekozen: Backend

***

# Week 3

Doelen:

<details close>
  <summary> Formulier "add movie" aanmaken </summary>

  ### Formulier aanmaken
  #### Competentie: Oriënteren en begrijpen

  Ik heb de voorbeeld html en css code voor een formulier gebruikt van de [voorbeeld code op de project tech GitHub](https://scrimba.com/scrim/co3f042a6a22d4846e9104959).

Het ingevulde formulier ziet er zo uit:

![form1](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/05882b09-ae13-47a0-91b7-b4ec78470f49)

  ### Data uit formulier weergeven
  De ingevoerde data uit het formulier wordt na het versturen weergeven op een pagina:

![addedmovie1](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/a28c9626-03b9-42ee-9d1f-8e970312d7e3)

  Dat heb ik gedaan met deze code: 

<img width="408" alt="addedmoviecode" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/29513eeb-32c4-465f-ae33-a0410703e8c2">

</details>

<details close>
  <summary> Database verbinden </summary>

  ### Database verbinden
  Ik heb mijn eigen database aangemaakt via MongoDB. Hierbij werkte het verbinden met de database als ik mijn hele uri neerzetten, dus inclusies wachtwoord dat voor iedereen zichtbaar was. 

  #### Error 1: uri pakt mijn .env niet
  Toen ik probeerde te verbinden via de uri waarmee hij de inlogdata uit het .env bestand haald, kreeg ik een error. 
<img width="1224" alt="uri_error1" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/54a1b6fb-ce40-436c-9871-8242940a5ac6">

 #### Oplossing error 1
In mijn uri verwijs in naar het wachtwoord met DB_password en in mijn .env bestand met DB_pass. Dus ik moest simpelweg zorgen dat die namen gelijk waren en toen was de uri wel correct. Toen kreeg ik een andere error. 

  #### Error 2: poort 8000 is already in use

<img width="841" alt="uri_error11" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/dbe52e19-f10a-4a88-8c38-8850f9543599">

 #### Oplossing error 2
Blijkbaar was het probleem dat ik 2x app.listen(8000) had staan in mijn server. Een helemaal bovenaan en een helemaal onderaan. Vandaar de error met "address already in use :::8000. 

</details>

Filmpje van een runthrough van mijn oefen branche:

https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/1e4ded52-c874-4108-a561-6cdad80867d3



***


# Week 4
Doelen: 

<details close>
  <summary> Data opslaan in database MongoDB </summary>

  ### Data uit formulier opslaan in database MongoDB:
  Ik heb hiervoor gekeken naar de voorbeeldcode die op de project tech Github stond om data over een bepaalde film op te halen uit de database en te laten zien in de terminal. Dat is deze code:

<img width="504" alt="mflixdataophalen" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/4d9395cd-5648-48bc-a704-ee06d88c942c">

Deze code heb ik vervolgens aangepast door er .insertOne van te maken. Ook heb ik de code om het antwoord van een formulier weer te geven op een pagina eraan toegevoegd. Hierdoor wordt er na het verzenden van een formulier een overzicht van de antwoorden weergeven op een pagina en wordt het toegevoegd aan de database. 
De code ziet er dan zo uit:
 
<img width="451" alt="addmovie2" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/e765406d-14bd-47c5-bfad-9e940fd6097e">

</details>

<details close>
  <summary> Aanmelden en inloggen </summary>

  ### Data uit aanmeld formulier opslaan in database MongoDB

Hiervoor heb ik dezelfde methode gebruikt als voor het opslaan van een film. Ik heb een nieuwe database aangemaakt genaamd 'gebruikers' met daarin een collectie genaamd 'accounts'. Momenteel bestaat het aanmaken van een account alleen maar uit een gebruikersnaam en wachtwoord. 

<img width="1130" alt="aanmelden" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/55e3cd0c-7db8-4318-a1f7-50eac22bc23c">


  ### Inloggen met gegevens uit de database

Om te kunnen inloggen met een bestaand account, wordt er gekeken if er in de database een resultaat te vinden is voor de combinatie van de ingevoerde gebruikersnaam en wachtwoord. Daarna wordt er een if else statement gebruikt om aan te geven of er een resultaat is = ingelofd, of niet = error, niet ingelogd. 
  
<img width="1114" alt="inloggen" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/62ec1f4f-756b-46e3-b592-6a0589ac4edd">

</details>

<details close>
  <summary> Linters </summary>

  ### ESLint
Mijn ESLint instellingen:

<img width="549" alt="eslint" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/78837f7e-6e2b-45ee-9d44-ab011af229ed">

</details>


***


# Week 5

Doelen: 

<details close>
  <summary> Lijst van alle toegevoegde films laten zien op pagina (handig voor favorieten feature later) </summary>

  ### Movies list met .toArray 
Eerst probeerde ik met res.send een lijst van alle toegevoegde films weer te geven na het verzenden van een film, maar dat lukte niet omdat ik dan html code stopte in de res.send in plaats van javascript. Ivo adviseerde mij om een view aan te maken. 

  #### Error 1: waarde van laatst toegevoegde film herkent hij niet
  
<img width="1019" alt="movielist" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/52ed4c8e-99cc-4088-ac9c-090d3f118ac0">

#### Oplossing error 1
Als oplossing hiervoor heb ik een variabele van de addedMovie (titel, plot en description) gemaakt. 

<img width="1163" alt="movielist_fix" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/ba53f75e-7a7e-4567-aa89-da129223783f">

</details>

<details close>
  <summary> XSS: Data Sanitisen </summary>

  ### XSS toepassen bij inloggegevens 

  #### XSS bij account aanmaken

Bij het aanmaken van een account moet de gebruiker zijn gebruikersnaam en wachtwoord invullen en hiermee wordt er een account aangemaakt. Deze data moet worden gesanitised, zodat bezoekers via dat inputveld geen aanslag op mijn site kunnen doen. 

<img width="495" alt="xss_signup" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/260a4f9a-1ea4-4c94-b9f1-280a3d754f69">

  #### XSS bij inloggen

Ook bij het inloggen kan de gebruikers gegevens invoeren, daarom moet deze ingevoerde data ook gesanitesed worden voordat het verder wordt gebruikt. 
<img width="451" alt="xss_login" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/f0756ee9-a835-4aee-94b5-37d6be14008b">

</details>

<details close>
  <summary> BcryptJS: Data encrypten </summary>

  ### Wachtwoord hashen opslaan

Om een wachtwoord te hashen heb ik bcrypt.hash gebruikt. De 10 staat voor hoe sterk het wachtwoord gehashed is. 

<img width="493" alt="crypt_signup" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/af974f93-156e-47ef-8596-a98c67b78cb2">

 ### Inloggen met wachtwoord dat gehashed is

Toen ik wilde inloggen door mijn wachtwoord in te voeren, lukte dat niet. Toen besefte ik mij dat het wachtwoord dat je invoerd ook gehashed moet worden en dan moet worden vergeleken met het gehashde wachtwoord in de database. Dit heb ik gedaan met bcrypt.compare. 

<img width="552" alt="crypt_inloggen" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/85a77a52-240f-44c5-b408-98a22175be78">

</details>

<details close>
  <summary> Express sessions </summary>

  ### Express session inloggen

Bij het inloggen wordt de sessie gekoppeld aan het account dat bij de gebruikte username hoort. 

<img width="575" alt="nainloggennaaraccount" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/2fcdf430-32d8-4748-bf98-45090a97dd76">

Ik heb toegevoegd dat je na het succesvol inloggen meteen naar de "mijn account" pagina wordt gestuurd. 

<img width="1063" alt="mijnaccount" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/cd9e99ba-7756-4811-9323-1deb3e72842d">


 ### Express session uitloggen
Verder wil ik dat als er al is ingelogd en je naar "inloggen" gaat, je niet opnieuw het inlogscherm krijgt, maar dat er komt te staan "je bent al ingelogd, wil je uitloggen?". Dit kan met de .destroy functie. Een verdere stap zou zijn dat als je al ingelogd bent, er uitloggen komt te staan in de nav. 

<img width="1253" alt="uitloggencode" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/13f7d479-a018-42fa-93da-092b84bf8bf5">

Ik heb er voor gekozen om nu de uitlogknop op de "mijn account" pagina te stoppen. 

![uitloggenhtml](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/0d89af71-42c4-40ac-8f08-a26afc0fd813)

</details>


***


# Week 6

Doelen: 

- Vragen: 
  - Multer error
  - heb ik xss goed toegepast
- Doen:
  - Eerste frontend html code omgezet in .ejs structuur
  - SLUG

<details close>
  <summary> Profielfoto uploaden </summary>

  ### File uploaden met Multer

Via "Mijn account" kun je een profielfoto uploaden:

![uitloggenhtml](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/5f9ac161-1a39-40b1-ae77-ae9d77722039)

  #### Error 1: de filename wordt niet herkend
Ik had alleen req.file.avatar gebruikt maar dan komt er "null" te staan als waarde in de database. 

![avatar_error_db](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/c081bb00-e81e-44f0-9ff7-e82fbaf42f68)

Na gegoogled te hebben kwam ik erachter dat er een path module is die het hele pad ophaalt. Via nodejs.org heb ik meer informatie opgezocht over de path module. [nodejs.org/api/path](https://nodejs.org/api/path.html)

  #### Oplossing error 1
Ik heb de path module gebruikt en nu komt wel het hele pad als waarde in de database.

#### Error 2: onjuiste url

<img width="485" alt="patherror" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/b7f5eb0b-10d7-453d-8cf7-3e3c9213523d">

In de source moet /static/weg worden gelaten. Dit kan worden gedaan met .replace ([Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace), hiermee vervang ik het /static/ gedeelte met leegte. 

#### Oplossing error 2
 
Dit is dan de code voor het hele pad wat in de img src moet staan in de html:

<img width="516" alt="path_clean" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/8052c67b-010e-47c1-ab2a-6ef008ee6c49">

#### Error 3: res.send status

<img width="858" alt="avatar_send_error" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/cca2ac80-2d15-4574-aea6-9c6bce77e375">

#### Oplossing error 3

Ik heb er dit van gemaakt en nu werkt het:
res.send(`Avatar succesvol toegevoegd.`);
Ik denk dat het probleem de ' haakjes waren en dat het dus geen backticks waren. 

</details>



***

# Week 7
Doelen: 

- Filteren en sorteren van api data met knoppen 
- Auto API kunnen koppelen aan gebruikers data --> gefavoriete auto komt bij gebruiker te staan --> handig voor favorieten functie. 
- Extra API met autodealers?

<details close>
  <summary> Gebruikersnaam wijzigen </summary>

  ### Gebruikersnaam wijzigen

  #### Error 1: ObjectId 

Ik probeerde te maken dat een gebruiker zijn gebruikersnaam kan wijzigen. Hiervoor heb ik de code over update uit de powerpoint over forms en databases gebruikt, maar ik krijg deze error en ik snapte niet hoezo. Ik heb hulp aan Ivo gevraagd. 

<img width="964" alt="wijzig_gebruikersnaam_error1" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/a3535fd8-27c8-4b62-a06f-d9360d906577">


  #### Error 2: new ObjectId

Ivo zei dat ik er _id: new ObjectId(req.body.id) van moest maken. Hier kreeg ik ook een error bij. 

<img width="647" alt="wijzig_gebruikersnaam_error2" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/e1a25c13-dbf8-4e92-9f4f-a87928f488ea">


  #### Oplossing errors

Ik mijn code voor het toevoegen en wijzigen van een profielfoto erbij gepakt en deze toegepast bij mijn code. Hierdoor heb ik updateOne({ username: username }, gebruikt in plaats van ObjectId gebruiken. Ook heb ik voor het gemak een constante voor req.body.updatedUsername aangemaakt. Dus nu zoekt hij naar de username van de user waarmee de sessie is gestart en wordt deze username aangepast naar wat er in het form is ingevuld. Vervolgens wordt de gebruiker geredirect naar de inlogpagina waar hij opnieuw kan inloggen. 

<img width="1350" alt="wijzig_gebruikersnaam_fix" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/fcdf7a58-bb7b-408d-8dcf-f8fb95afab21">

</details>


<details close>
  <summary> Wachtwoord wijzigen </summary>

  ### Wachtwoord wijzigen

 #### Error 1: null

Ik kreeg als nieuwe wachtwoord waarde "null" terug. 

<img width="636" alt="wijzig_wachtwoord_error" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/a14ce9d8-c38c-4ca6-a574-7b5555f83261">

 #### Oplossing error 1

Ik vroeg aan ChatGPT waarom ik als waarde "null" terug kreeg. Ik was vergeten om "err" toe te voegen aan de bcrypt.hash. 

<img width="707" alt="wijzig_wachtwoord_fix" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/05508cdc-7230-4097-be04-27a3e2726e58">


</details>


<details close>
  <summary> Email wijzigen </summary>

  ### Email wijzigen

Dit is hoe ik het email wijzigen heb gedaan. Hiervoor heb ik de code voor het wijzigen van een gebruikersnaam gebruikt. In plaats van opnieuw moeten inloggen, wordt de gebruiker meteen opnieuw herleidt naar de "my account" pagina waar het nieuwe emailadres meteen zichtbaar is. 

<img width="1163" alt="wijzig_email" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/dd4d717c-9c30-4321-a223-581f585a1a18">

</details>

<details close>
  <summary> Account verwijderen </summary>

  ### Account verwijderen

 #### Error 1: sessie error

Het is gelukt om het account uit de database te verwijderen, maar na het verwijderen kreeg ik deze error. Hij wil de pagina "my account" nog laden, omdat de sessie nog steeds bezig is, maar er dus geen gebruiker meer is waarvan hij de data kan ophalen.  

<img width="1037" alt="verwijder_account_error" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/21518c8a-8b1d-40f8-a58d-9d7d0a51f067">

 #### Oplossing error 1

Ik heb dit opgelost door na het verwijderen van het account de sessie te beëindigen. 

<img width="1173" alt="verwijder_account_fix" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/b3428ccf-044d-4871-9c7d-d217683fcf48">

</details>


***


# Week 8
Doelen: 


<details close>
  <summary> Grote "testing" merge 1 </summary>

  ### Backend code merge 1

Op dinsdag 2 april hebben wij een grote merge gedaan. Hierbij heb ik mijn code naar testing gepusht en vervolgens heb ik samen met Esmé haar code ook naar testing gepushed. Hierbij hebben wij samen de merge conflicten opgelost. Dit was de eerste keer dat wij onze backend codes hebben samengevoegd. Dit is succesvol gegaan. 

<img width="192" alt="grote_commit" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/4509e300-628c-4450-b043-51d68502ea16">


</details>

<details close>
  <summary> .env zichtbaar </summary>

  ### Security issue: .env zichtbaar
.env bestand was zichtbaar op GitHub

<img width="657" alt="env" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/1f0ff3d6-be8c-4b6c-8519-3c14c3b56bdd">

Ging de .gitignore checken en ik zag dat er overal een sterretje voor stond. Hierdoor werken die bestanden niet genegeerd. 

<img width="593" alt="gitignore_fout" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/dd3b7a00-c27e-4405-a216-2031bb90096e">

Na de sterretjes weg te hebben gehaald en het wachtwoord veranderd te hebben, ging ik het pushen en checken of .env nog steeds op GitHub te zien was. Dit was helaas nog steeds zo, ook al stond het nu wel goed in de .gitignore. 


  #### Oplossing
Op google ging ik zoeken naar een oplossing voor dat mijn .env bestand nog steeds op GitHub werd vertoond, ook al staat het in de .gitignore. 
op [stackoverflow](https://stackoverflow.com/questions/38983153/git-ignore-env-files-not-working) vond ik een antwoord hierop. Het kwam doordat .env ooit online stond, dat dat nu niet genegeerd meer wordt. Om dit op te lossen moest ik het .env bestand uit de cache verwijderen met een command. 

<img width="751" alt="env_oplossing" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/446e7cf3-d4ec-4106-86f5-ba30b7cf5582">


</details>

<details close>
  <summary> Favorieten </summary>

  ### Item toevoegen aan favorieten

Ik had een idee voor een stukje code waarmee je via een knop, met daarachter een form met een post-request en een input met subit, een item aan jouw favorieten kon toevoegen. Echter werkte dit niet meteen. Esmé ging verder met het uitwerken van de "favorieten" functie, dit was tevens ook haar taak. Hieronder is de voor mijn ideetje te zien:

<img width="501" alt="favorieten_poging1" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/80cb5efd-bf5b-4605-95ac-2e43ed1d8f14">

</details>


<details close>
  <summary> Imagemin </summary>

  ### Imagemin poging

Wij hebben erg veel afbeeldingen, omdat elke auto uit de api een eigen afbeelding bevat. Dit zijn er ongeveer 50. Het is veel werk om die allemaal zelf te moeten compressen, daarom wilde ik de module Imagemin proberen te gebruiken. Ik heb de code overgenomen die op de [imagemin pagina van de npmjs site](https://www.npmjs.com/package/imagemin) staat. Helaas kreeg ik hierbij een error. 

<img width="1104" alt="imagemin_error" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/f7e5cacc-b7b2-42da-ab4b-5ae77d1f2de1">

Ik heb hulp gevraagd aan Ivo en hij legde mij uit dat de Imagemin module een module is die je niet constant hoeft uit te voeren, maar eigenlijk maar 1x om je plaatjes 1x kleiner te maken. Ik kwam erachter dat deze module dus anders werkt dan ik dacht en heb ervoor gekozen om deze nu niet toe te passen in het project. 

</details>


<details close>
  <summary> Grote "testing" merge 2 </summary>

  ### Backend code merge 2
Op vrijdag 5 april hebben wij een tweede grote merge naar testing gedaan. Hierbij heeft eerst Furkan zijn code voor build, sorteren en filteren gepusht, daarna Esmé haar backend code voor favorieten en daarna ik mijn complete backend code en alle pagina's die ik van HTML naar EJS heb omgezet. Toen ik mijn code wilde mergen kreeg ik een conflict-melding:

<img width="453" alt="merge2" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/03804dfe-564e-4afa-a958-b6248488e1ca">

  #### Conflicten
Er waren een aantal conflicten die ik zelf rustig heb opgelost. Dit waren de conflicten: 

<img width="501" alt="merge2_conflicten" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/ceb987fe-61cc-4f1f-9ab2-644cf8a53a82">

Het mergen was succesvol gegaan. 

<img width="503" alt="merge2_opgelost" src="https://github.com/Lawlzilla7/ProjectTech-Team2/assets/150782330/05dde2b2-f1ca-4672-acde-5316ee5c57a7">

</details>


<details close>
  <summary> Omgezette HTML pagina's </summary>

 ### HTML pagina's die ik heb omgezet naar ejs en werkend heb gemaakt:
 - Index
 - Signup
 - Login
   - Logged in
   - Notloggedin
 - Build
 - Account
   - Update_email
   - Update_password
   - Update _ username
   - Delete_account
   - Account deleted

</details>

<details close>
  <summary> Main merge </summary>

  ### Main merge 1



</details>


- Inleveren op zondag 7 april voor 29:59
***


# Week 9
Doelen: 
- Presentatie op 11 april


***



# Bronnenlijst

<details open>
  <summary> Bronnen </summary>

  Nb. Wees specifiek ('css-tricks' als bron is bijv. niet specifiek genoeg). 
  Nb. ChatGpT en andere AI horen er ook bij.
  Nb. Vermeld de bronnen ook in je code.

  1. [Voorbeeld code voor formulier op: de project tech GitHub](https://scrimba.com/scrim/co3f042a6a22d4846e9104959).
  2. [Informatie over node path module op: nodejs.org](https://nodejs.org/api/path.html)
  3. [Uitleg over .replace op: Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace) 
  4. [Oplossing voor gitignore env file op: stackoverflow](https://stackoverflow.com/questions/38983153/git-ignore-env-files-not-working)
  5. [ChatGPT 3.5](https://chat.openai.com/)
  6. [Uitleg over imagemin op: de npmjs site](https://www.npmjs.com/package/imagemin)

</details>