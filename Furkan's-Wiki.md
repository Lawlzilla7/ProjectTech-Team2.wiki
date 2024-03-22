Furkan

# Ontwerpen en uitwerking begin scherm 1-3 2024

Ik heb gewerkt aan de zerostate pagina. Eerste heb ik het aan het ontwerp van de pagina in Figma, Het logo moet centraal staan vandaar dat het zo groot in het midden staat met de titel erachter met wat overlap voor diepte.

![image](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/e9590eff-cda3-48e1-b0c3-0f04ff697de0)

Daarna heb ik dit uitgewerkt en het gecodeerd het enige wat er nog niet inzit op dit moment zijn de animaties want we zijn er op dit moment nog niet helemaal uit of we het willen animeren in code of een video willen gebruiken.

![Hoofdscherm](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/cda5db98-4e25-4ca1-973e-a5d9e13c690f)

Er zitten een paar verschillen in zoals de knop is net iets kleiner en de tekst is groter omdat het beter past op een mobiel scherm. De knoppen bovenaan zijn op dit moment nog place holders en daar komen iconen voor op de plek.

## Code van knop
Voor de code hiervan check commit 1bcac57

# 8-3-2024 Week 4

Vandaag begonnen met swiperJS proberen toe te passen aan op onze website voor het samenstellen van de auto waarmee je gebaseerd op die resultaten van het samenstellen suggesties voor autos. 

als allereerste heb ik de basis opmaak gemaakt met simpel css en html

![image](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/5397bb93-97a3-4c98-aa77-c2fba2af3b51)

Daarna heb ik geprobeerd om swiper hierin te implementeren maar dat gaat niet zo soepel omdat het lastiger is meerdere swiper objecten onder elkaar te zetten en het wordt snel verwarrend daardoor.

# Week 5 15-03-2024

Heb deze week de swiper objecten kunnen implementeren dat was best lastig omdat wij meerdere sliders onder elkaar hebben ipv 1 per pagina, De styling hiervan was ook een probleem omdat er heel veel dingen zijn die van elkaar afhangen. 

Uiteindelijk is het mij wel gelukt met de deze code: 

```html
      <figure class="CarWithButtons">
        <div class="swiper-container swiper-no-swiping" id="swiper1">
          <div class="swiper-wrapper">
            <div class="swiper-slide">
              <img src="./images/green.png" alt="A picture of a green Audi TT">
            </div>
            <div class="swiper-slide">
              <img src="./images/red.png" alt="A picture of a red Audi TT">
            </div>
            <div class="swiper-slide">
              <img src="./images/blue.png" alt="A picture of a blue Audi TT">
            </div>
          </div>
          <div class="swiper-button-prev" onclick="BodyKnopPrev()"></div>
          <div class="swiper-button-next" onclick="BodyKnopNext()"></div>
        </div>
      </figure>
```

Ik ben ook begonnen met het laten werken van de waardes doorsturen zodat wij het kunnen sorteren gebaseerd op je keuzes.

```jsx
const BodyKnopPrev = () => {
    BodyWaarde -= 1;
    ChangeBody(BodyWaarde);

    console.log("body waarde = " + BodyWaarde);
}

const BodyKnopNext = () => {
    BodyWaarde += 1;
    ChangeBody(BodyWaarde);

    console.log("body waarde = " + BodyWaarde);
}
```

Daar heb ik deze functies bij geschreven die een waarde optellen wanneer je op een swiper knop drukt. 

```jsx
const ChangeBody = (BodyWaarde) => {
    let image = document.querySelector('#CarBody');

    if (BodyWaarde === 1) {
        image.src = '/images/green.png';
    } else if (BodyWaarde === 2) {
        image.src = '/images/red.png';
    } else if (BodyWaarde === 3) {
        image.src = '/images/blue.png';
    }

}
```

Met deze functie wordt de afbeelding veranderd aan de bovenkant

Die waarde wordt later doorgestuurd met deze functie nadat je op de opslaan knop drukt:

```jsx
const SendBuildData = () => {
    console.log("body waarde = " + BodyWaarde + " Velgen waarde = " +
        VelgenWaarde + " Kleur waarde = " + KleurWaarde);
    
        return KleurWaarde + VelgenWaarde + BodyWaarde;
}
```

![image](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/810181dd-ff51-418f-aca8-b8732b5b9095)

Dit is hoe de pagina er nu uit ziet enige wat er nog bij moet komen zijn de definitieve afbeeldingen voor de verschillende onderdelen en kleuren

# Week 6 22-3

## Polish

Vandaag verder gegaan met polishen van de auto bouw pagina heb animaties toegevoegd zoals wanneer je van onderdeel of kleur wisselt
en ook dat de afbeelding aan de bovenkant verandert het enige wat nu nog moet zijn de juiste afbeeldingen ipv gekleurde vakken.

![animaties](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/9e926e3b-8b1c-44eb-bbf4-a464acf4551d)
## Taakverdeling in projects

We zijn ook begonnen met de taakverdeling in GitHub projects
![image](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/24011f1d-2544-4d3a-b25c-289d87ceb726)

## Mergen

Deze week hebben wij ook het begin gemaakt met het mergen van de individuele branches in de testing, Ik heb daarbij de merge conflicten opgelost omdat er uiteindelijk best wat conflicten waren omdat wij de front enders nog geen back end bestanden hadden in ons project en er moesten daarom best wat dingen verschuiven.
![image](https://github.com/Lawlzilla7/ProjectTech-Team2/assets/33451668/c833b84d-f282-4298-a231-e17cf5baf353)

