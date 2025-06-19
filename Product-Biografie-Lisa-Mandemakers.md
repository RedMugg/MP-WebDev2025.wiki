# Meesterproef Documentatie Lisa Mandemakers

## Week 1

### Maandag 12 mei

#### Leerdoelen
- Leerdoelen moeten duidelijker en gevarieerder.
- Beschrijf ook waarom en hoe je deze gaat aanpakken.

#### Briefing
- Limieten van de klant bepalen.
- Hoofddoel van de klant achterhalen.
- Communicatiemethoden met de opdrachtgever vastleggen.
- Huisstijl & designopties bespreken:
  - Componenten
  - Logo’s
  - Kleuren
- Verwachtingen voor de komende 5 weken.
- Contactpersonen bepalen.
- Testmethodes bespreken.
- Feedbackgesprekken inplannen.
- Doelgroep bepalen.
- Voorbeeldplanning + milestones maken.
- Bedrijfsonderzoek:
  - Wat of wie is het bedrijf?
  - Wat is de kracht?
  - In welke branche zit het bedrijf?
- No-go’s vaststellen.
- Coachgesprekken voor individueel en teamverband.
- GitHub features en coding standards checken.
- Vrijdag: debriefing.
- Duidelijke comments schrijven.
- CSS overzichtelijk houden.
- Aparte root stylesheets gebruiken.
- Vragen naar voorkeur voor Wordpress of ander systeem.

---

### Dinsdag 13 mei – Eerste Meeting met Opdrachtgever



<img width="412" alt="Scherm_afbeelding 2025-05-13 om 14 20 08" src="https://github.com/user-attachments/assets/70f3769b-7226-4e25-8dc9-89118152062a" />
<img width="412" alt="Scherm_afbeelding 2025-05-13 om 14 20 01" src="https://github.com/user-attachments/assets/932193e7-cc7f-4aba-abeb-7f5a06a1d3a0" />

#### Bevindingen
- Data nog niet in WordPress.
- Minimaal 10 kunstenaars weergeven.
- Engels ↔ Nederlands vertaling vergelijken (zelf of via API).
- Lettertype staat vast.
- Vrije huisstijlkeuze.
- Menu met uitschuivend paneel.
- **Doelgroep**: jonge creatieven + docenten.
- Instructieboekje niet te ingewikkeld.
- Testen buiten CMD met studenten zonder UX/webdesign ervaring.
- Accessibility belangrijk, maar niet te diepgaand.
- Structuur: Sanne’s code aanhouden.
- Gebruik van **P5.js** aanbevolen.
- Achteraf uitleggen waarom bepaalde keuzes gemaakt zijn.

---

### Woensdag 14 mei – Designgesprek met Cyd

- Codeconventies afspreken.
- Pushing/planning afspreken.
- Bescherm branches via GitHub rules.
- Pull request met beschrijving.
- Reviews en comments gebruiken.
- Issues gebruiken.

---

### Donderdag 15 mei – Feedback Sanne

- Eigen stijl voor kunstenaarsdetailpagina.
- SVG filters gebruiken.
- **ShaderGradient.co** voor bewegende gradients.
- Scroll-triggered animaties (CSS) overwegen.

---

### Vrijdag 16 mei – Debriefing + Voorbereidin

#### Mijn Rol
- 3 huisstijlsheets
- Layout moodboard
- Inspiratie: Cosmos website
- GSAP tutorial geprobeerd, nog niet gelukt

#### Feedback Yuri
- Meer contrast, minder wit/grijs/gradient.
- Toevoegen: About us & Contact.
- Grid is te standaard.
- **Kunstwerk-sectie**:
  - Werk zelf
  - Kunstenaar
  - Oefening (via pop-up of iFrame).
- Pop-up: functioneel, zonder effecten.
- WordPress: liever geen posts/pages, alles eruit.
- Excel handig voor filtering/sortering.

---

## Week 2

### Maandag 19 mei – Coachgesprek Vasilis


---

### Dinsdag 20 mei – GSAP met Cyd

gsap code: 


```js 

gsap.registerPlugin(ScrollTrigger);
const contents = gsap.utils.toArray("#scrollContainer .content");
const scrollImages = document.querySelector(".scroll-items");
const textItems = document.querySelector(".textItems");

// Scroll animatie voor de content-secties
gsap.to(contents, {
  xPercent: -100 * (contents.length - 1),
  ease: "none",
  scrollTrigger: {
    trigger: "#scrollContainer",
    pin: true,
    scrub: 0.5,
    snap: {
      snapTo: gsap.utils.snap(1 / (contents.length - 1)), // snap per sectie
      duration: 0.15,
      ease: "power1.inOut"
    }
  }
});

// scroll de voorste foto's horizontaal
gsap.to(scrollImages, {
  x: 0,
  ease: "none",
  scrollTrigger: {
    trigger: "#scrollContainer",
    start: "top top",
    end: "bottom -0%",
    scrub: true,
  }
});

// scroll de tekst
gsap.to(textItems, {
    y: -480,
    ease: "none",
    scrollTrigger: {
      trigger: "#scrollContainer",
      start: "top top",
      end: "bottom -0%",
      scrub: true,
    }
  });

ScrollTrigger.create({
    trigger: "#scrollContainer",
    start: "top 25%",
    end: "bottom -10%",
    onEnter: () => gsap.to("#imgScrollContainer", {opacity: 1, height: 500, duration: 0.3}),
    onLeave: () => gsap.to("#imgScrollContainer", {opacity: 0, height: 0, duration: 0.3}),
    onEnterBack: () => gsap.to("#imgScrollContainer", {opacity: 1, height: 500, duration: 0.3}),
    onLeaveBack: () => gsap.to("#imgScrollContainer", {opacity: 0, height: 0, duration: 0.3}),
  });


  ScrollTrigger.create({
    trigger: "#scrollContainer",
    start: "top 25%",
    end: "bottom -10%",
    onEnter: () => gsap.to("#textScrollContainer", {opacity: 1, duration: 0.3}),
    onLeave: () => gsap.to("#textScrollContainer", {opacity: 0, duration: 0.3}),
    onEnterBack: () => gsap.to("#textScrollContainer", {opacity: 1, duration: 0.3}),
    onLeaveBack: () => gsap.to("#textScrollContainer", {opacity: 0, duration: 0.3}),
  });
```

- Client moet de gewenste acties volgen.
- **Plan voor woensdag**:
  - Detailpagina
  - Huidige section committen → main
  - Nieuwe branch aanmaken

#### Productbiografie bijhouden:
- Opdracht
- Design
- Proces

---

### Woensdag 21 mei

#### Werken aan Generative art
```js const canvasCount = 3;
const canvasSize = 240;
let sketches = [];

function createThumbnails() {
  sketches.forEach(sk => sk.remove());
  sketches = [];

  for (let i = 0; i < canvasCount; i++) {
    sketches.push(new p5((p) => {
      let seed = Date.now() + i * 12345;
      let t = 0;

      let baseHue, styleType;

      p.setup = function () {
        let cnv = p.createCanvas(canvasSize, canvasSize);
        cnv.parent('thumbnail-container');
        p.noiseSeed(seed);
        p.randomSeed(seed);
        p.colorMode(p.HSB, 360, 100, 100, 100);

        styleType = seed % 5;
        baseHue = p.random(360);
      };

      p.draw = function () {
        t += 0.01;
        p.background(255);
        p.translate(p.width / 2, p.height / 2);
        p.noFill();

        switch (styleType) {
          case 0: drawRings(p, t, baseHue); break;
          case 1: drawGrid(p, t, baseHue); break;
          case 2: drawSpiral(p, t, baseHue); break;
          case 3: drawBlob(p, t, baseHue); break;
          case 4: drawSoundWaves(p, t, baseHue); break;
        }
      };
 ```

- Gesprek met Cyd
- Weekly Nerd
- Werken aan detailpagina:
  - Werk
  - Kunstenaar
  - Oefening in popup

#### Code Review - Cyd
- Codeconventies document in README.
- Lage streepjes & camelCase verbeteren.
- Ontwerp mogelijk te druk.

---

### Donderdag 22 mei – Feedback Sanne

- Opslaan-knop voor docenten.
- GSAP: minder motion, achtergrond invullen.
- Tekst vasthangen aan achtergrond.
- Mobile-first aanpak.

---

### Vrijdag 23 mei – Feedback Yuri

- Extra control om gradients uit te zetten.
- Menu is lomp → subtieler, afgeronde hoeken.
- Filters toevoegen.
- Opdrachten structureren.
- **Illustratie genereren** bij opdrachten.

---

## Week 3

### Maandag 26 mei – Coachgesprek Vasilis

- A3 vouwen tot klein boekje.
- Klant is tevreden – top!
- Bewegend beeld:
  - Short URLs gebruiken.

---

### Maandag 2 juni – Feedback Yuri

- Check laadtijd van JavaScript.
- Nieuwe lijsten voor oefeningen.
- Aparte oefening-pagina’s.

#### Print Sheets
- Voorzijde + achterzijde van opdrachten.
- Mooie afbeelding = groot weergeven.
- Geen ronde hoeken → te web-achtig.
- Code compact houden.
- Houd het **kaal & minimalistisch**: _Less is more!_
- Buttons alleen outline.
- Geen iconen bij knoppen.
- Voorkeurenknop kleiner.

#### Header
- Items dichter bij elkaar.
- Header moet kunnen inklappen/uitklappen.

#### Index
- Background verwijderen.
- Grotere tekst op homepagina.


### Detail page,
Ik heb later verder mogen itereren op de detail page. Daarbij heb ik ook aan responsibility gedacht:

```css @media (max-width: 600px) {
  .textContainer {
    justify-content: start;
  }

  .threeImageContainer {
    flex-direction: column;
  }

  .topSectie {
    align-items: center;
    flex-direction: column;
    justify-content: center;
  }

  .artImage {
    width: 100%;
    opacity: 50%;
  }

  .description {
    position: absolute;
  }




  .threeImageContainer img {
    width: 100%;
    max-width: 500px;
    height: 300px;
    object-fit: cover;

  }




}
```





---
## week 4
### 4 juni – Gesprek met Cyd
#### Verder werken aan generative art
```js       // -- SPIRAL: variatie in aantal lagen, noise schaal & snelheid per laag
      function drawSpiral(p, t, baseHue) {
        let layers = 2 + Math.floor(p.noise(seed) * 3);
        for (let layer = 0; layer < layers; layer++) {
          let hue = (baseHue + layer * 40 + seed * 0.5) % 360;
          let fillCol = p.color(hue, 60, 80, 50);
          let strokeCol = p.color(hue, 80, 60, 100);

          p.fill(fillCol);
          p.stroke(strokeCol);

          p.beginShape();
          let currentT = 0;
          let speedMod = 0.1 + p.noise(layer * 0.3, seed * 0.2) * 0.1;
          for (let i = 0; i < 500; i++) {
            let r = 0.5 * i + p.noise(i * 0.01, layer * 0.5) * 20;
            let x = r * p.cos(currentT);
            let y = r * p.sin(currentT);
            p.vertex(x, y);
            currentT += speedMod + p.noise(i * 0.01, t + layer * 10) * 0.05;
          }
          p.endShape();
        }
      }
```


---

### 6 juni – Feedback Yuri

#### Testen!
- Testopdrachten geven, zoals:
  - Oefening bekijken
  - Pagina printen

#### To-do’s
- Alle opdrachten moeten dynamisch worden.
- List view toevoegen.
- Generatieve kunst verder uitwerken.
- Print stylesheets:
  - Dubbelzijdig
  - Pagina’s selecteerbaar maken

#### Domein
- Online zetten op: `aiaiai.art`
- Git repo met volledige code delen

#### Verantwoorde Website Pagina
- Waarom is deze site goed gecodeerd?
- Welke code is overgenomen van Sanne?
- Waarom is Sanne’s code goed?
- Designkeuzes (zoals: Atkinson Hyperlegible font)


## Week 6
#### Presentatie
- Testresultaten tonen!

### Leerdoelen reflectie

#### JS Libraries
Ik heb kennisgemaakt met de JavaScript-library P5. In het begin vond ik het lastig te begrijpen, vooral omdat de structuur en manier van werken anders was dan ik gewend was. Maar na wat meer herhaling en oefenen begon het steeds duidelijker te worden, en ging het me uiteindelijk een stuk beter af. Door verschillende voorbeelden te analyseren en zelf aanpassingen te maken, kreeg ik meer grip op hoe P5 werkt en hoe ik het kon gebruiken om mijn ideeën om te zetten in code. De opdrachtgever Yuri was ook erg tevreden met het eindresultaat van de generatieve kunst die ik heb gemaakt. Dit gaf me een extra boost in zelfvertrouwen. Daarom vind ik dat dit leerdoel behaald is en ik trots mag zijn op wat ik heb bereikt.

#### vSamenwerken
We hebben naar mijn mening heel goed samengewerkt. Na elke meeting met Yuri namen we de tijd om samen te zitten en de taken te verdelen. Dit verliep soepel en gestructureerd, wat ervoor zorgde dat we efficiënt konden werken. Binnen het team had iedereen zijn eigen specialiteiten en die wisten we goed te benutten. Zo richtte ik me vooral op de front-end werkzaamheden, terwijl andere teamleden zich meer bezighielden met de back-end. Die rolverdeling werkte in ons voordeel. Daarnaast hebben we gebruikgemaakt van Trello om overzicht te houden op de voortgang en hadden we dagelijks contact via de groepsapp. Dit maakte het makkelijk om ook vanuit huis dingen te bespreken en snel beslissingen te nemen. Al met al vond ik het een fijne en productieve samenwerking waarbij iedereen zijn verantwoordelijkheid nam.

#### GSAP
In de eerste weken van het project heb ik gewerkt aan een toffe GSAP-fotoscroll-animatie. Hier heb ik best lang aan gezeten, omdat ik in het begin niet precies begreep hoe GSAP werkte. Door veel te proberen en documentatie te lezen, begon het steeds beter te lukken. Uiteindelijk had ik een mooie en dynamische scroll-animatie gemaakt waar ik zelf erg trots op was. Helaas vond de opdrachtgever, Yuri, de animatie iets te druk en overweldigend voor de website, waardoor we hebben besloten deze uiteindelijk niet toe te voegen. Toch kijk ik met een goed gevoel terug op dit onderdeel van het project. Ik heb er ontzettend veel van geleerd, zowel over animatie in webdesign als over het toepassen van GSAP. Dat de animatie werkte en er visueel sterk uitzag, was voor mij al een mooie persoonlijke overwinning.

