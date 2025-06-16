# Product Biografie: Jamie Hart

## Inleiding

Dit is de product biografie van Jamie Hart. Hierin is per week mijn process te zien, wat ik heb gedaan aan het project, wat voor vooruitgang ik heb gemaakt en of/op welke manier ik aan mijn leerdoelen heb gewerkt.
<nav>
<a href="#week-1">Week 1</a>
<a href="#week-2">Week 2</a>
<a href="#week-3">Week 3</a>
<a href="#week-4">Week 4</a>
<a href="#week-5">Week 5</a>
</nav>




## Week 1
- Pintrest
- Moderne kunst musea (Sites)
- [Monopo](https://monopo.london/)

### Inspiratie ontwerp
In de eerste week van het project hebben we vooral inspiratie gezocht, om een start ontwerp voor de site te kunnen maken. 
Een van mijn leerdoelen was ook dat ik meer wilde toevoegen of inbrengen in het ontwerpprocess. 
Ik heb daarvoor op Pintrest gezocht voor welke style en kleuren ik passend vond. De kunst op de site van AI is veel abstract en modern dus, ging ik daar ook veel op zoeken en had de volgende dingen gevonden. 

Eerst dachten we om het allemaal heel strak en licht te maken, maar dat bleek een beetje te saai en simpel te zijn, vergeleken met de kunst die op de site kwam dus dat pasde niet.
Toen gingen we kijken naar andere sites en kwamen we op een paas verschillende voorbeelden.
![Monopo achtergrond](https://github.com/user-attachments/assets/adb91d07-d856-419d-bf1e-65766a072eaa)

Ik had deze site gevonden van Monopo London en dat vond derest van de groep ook mooi en dat wilde wij toen gebruiken.

Deze bewegende achtergrond vonden wij wel mooi en leek een goeie toevoeging aan de site voor op de achtergrond van de pagina.
Ik heb dat toen gemaakt met een radial gradient die met javascript verbonden is aan de muis en dat zag er zo uit:
![Week 1 gradient](https://github.com/user-attachments/assets/a5cacf4f-0cba-4014-8568-24854f486921)

In dit opzicht heb ik dus al aan mijn leerdoel gewerkt van meer toevoegen aan het design en meer input in het ontwerpprocess en is het ook meteen geslaagd.
De feedback op het idee van de bewegende achtergrond was positief alleen mocht het contrast op de kleuren wat beter. Verder was de navigatie in de header heel erg groot en was die ook niet nodig op de andere pagina's. Die moest dus inklapbaar worden om zo ruimte te besparen op de pagina. 




## Week 2
De tweede week begon ik met een begin maken aan de accesibility. Hierbij heb ik veel aan mijn leerdoel van javascript gewerkt. Ik had naar de code van Sanne gekeken voor de opbouw van het block waarin de voorkeurs opties stonden. Daaruit heb ik de font-size aanpassen, en de light en dark mode gehaald die wij tot nu toe kunnen gebruiken. 
Ik had nog nooit eerder een color scheme toggle gebruikt en moest dus eerst uitzoeken hoe dat werkte. 
Ik kwam toen op de root aanpassen aan de hand van color-schemes.

Dus heb ik een color scheme voor een dark mode gemaakt met donkere variaties van de huidige kleuren en deze color-scheme dark gegeven. 
Toen met javascript heb ik de radiobutton verbonden aan de color-scheme en de toggle werkend gemaakt. Toen zag ik ook dat er een manier was om de color-scheme automatisch aan de mode van het browser te koppelen en heb ik dat ook toegepast en getest en dat werkte. 
Als een browser dark mode gebruikt detecteerd de javascript dat en gebruikt het automatisch de dark colorscheme.
```
const root = document.documentElement;
const colorRadios = document.querySelectorAll('input[name="colorMode"]');

  function applyTheme(mode) {
    if (mode === 'dark') {
      root.setAttribute('data-color-scheme', 'dark');
    } else if (mode === 'light') {
      root.removeAttribute('data-color-scheme');
    } else if (mode === 'auto') {
      const prefersDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
      if (prefersDark) {
        root.setAttribute('data-color-scheme', 'dark');
      } else {
        root.removeAttribute('data-color-scheme');
      }
    }
  }
```

Voor de font-size merkte ik dat bij de knoppen die Sanne gebruikte, deze verplaatsten als je klikte, dus leek het mij beter om een slider te gebruiken, want dit maakte het soepeler en makkelijker om de font-size aan te passen. Je kan zo ook makkelijker zien wanneer het groot genoeg is en de tekst leesbaar is. 
Bij de slider hoef je nu niet je muis te verplaatsen om de lettergrote op de juiste maat te krijgen, maar gewoon in 1 keer slepen tot de juiste grootte. Het probleem dat ik merkte met mijn javascript code was dat doordat de code ervoor zorgte dat de waarde van de font-size eruit kwam in pixels, deze helemaal niet responsive meer was voor view-width. Het lukte mij helaas niet om te te laten werken en responsive te blijven, dus heb ik dit tijdelijk gelaten en als er tijd over was, zou Stephan er naar kijken, omdat dit wel belangrijk was voor accesibility, maar voor onze doelgroep waarschijnlijk niet heel erg van toepassing was.

Tot slot heb ik voor deze opties aan de buttons en de range localStorage verbonden. Hierbij heb ik code die ik heb gebruikt bij Browser Technologies deel overgenomen en aangepast zodat het werkte voor alles in dit bedienings paneel.
```
document.querySelector('form').addEventListener('click', function() {
    // Pak van dit formulier (this) de formulierdata (met new FormData)
    let formData = new FormData(this)

    let temporaryObject = {}
    // Sla dat op in localStorage
    for (const keyValue of formData.entries()) {
      temporaryObject[keyValue[0]] = keyValue[1]
    }

    // Sla dat laatste op in localStorage..
    localStorage['mijn-form'] = JSON.stringify(temporaryObject)

    console.log('localStorage', localStorage['mijn-form'])
  });

  if (localStorage['mijn-form']) {
    const storedData = JSON.parse(localStorage['mijn-form']);

    for (const key in storedData) {
      const inputField = document.querySelector(`[name="${key}"]`);
      if (inputField) {
        // Voegt de waarde van de slider uit de local storage toe aan de label en zet de slider op de juiste waarde.
        // Ook wordt de de fontsize op de pagina aangepast aan wat er uit de local storage gehaald wordt.
        // if (inputField.type === "range") {
        //       inputField.value = storedData[key];
        //       slider.dispatchEvent(new Event('input'));
        //       }

        // Vult de value van de radio button in met de waarde die in de local storage staat.
         if (inputField.type === "radio") {
                var input = document.querySelector(`[name=${key}][value=${storedData[key]}]`)
                if (input) {
                  input.setAttribute ("checked", "checked")
                } 
            }
      }
    }
  }

  // Past de colorscheme die in de local storage staat toe aan de pagina.
  const storedColorMode = localStorage.getItem('colorMode');
if (storedColorMode) {
  applyTheme(storedColorMode);
}

```
In het scherm zit ook nog de optie om animaties rustiger of uit te zetten. Dit werkt nog niet maar dit kan gebruikt worden om bepaalde hovers, of het bewegen van de gradient op de achtergrond stil te laten staan of langzamer te laten bewegen.




## Week 3
De opdrachtgever wilde graag een verticale header in plaats van een traditionele horizontale header. Deze header hadden wij al gemaakt maar deze was erg groot en moest dus inklapbaar gemaakt worden. Daar ging ik aan werken. Ik had al met details in html gewerkt en dit leek mij dus de meest logische optie ervoor. Ik moest wel de html structuur van de huidige navigatie omzetten en aanpassen. 
De html voor de header bevatte eerst div's en een ul met li's en dit heb ik semantisch gemaakt door zoals het hoort het op te bouwen uit een <nav> tag met daarbinnen <a>'s inplaats van li's. De code zag er dus als volgt uit.
```
<header>
      <details id="headerCollapsNavBar">
        <summary class="headerNavBarIcon">☰</summary>
          <nav class="headerNavBar">
            <a href="/">Home</a>
            <a href="/overview">Collection</a>
            <a href="">Contact</a>
          </nav>
      </details>
  </header>
```

Het probleem waarbij ik hierbij tegenaan liep, was dat een details niet zoals andere html elementen geanimeerd kan worden, maar gelukkig is daar door een nieuwe functie in CSS wel een manier voor. 
Uit de video op youtube van Kevin Powell ging ik proberen dit te doen en toen dit niet lukte heb ik Sanne om hulp gevraagd en heb ik het uiteindelijk aan de praat gekregen. Zo kon de header naar de zijkant uitklappen en animeerde deze smooth.

Dit was de code die nodig was om dit te laten lukken.
```
* {
  interpolate-size: allow-keywords;
}

#headerNavigationDetail::details-content {
  background-color: var(--colorHighlightWhite);
  
  height: 100%;
  width: 0;
  transition: 
    width 0.5s,
    content-visibility 1s; 
  transition-behavior: allow-discrete;
}

#headerNavigationDetail[open]::details-content {
  width: auto;
}
```



## Week 4
Deze week heb ik vooral aan algemene styling gewerkt. Ik heb na een gesprek met Sanne eraan gewerkt om de bewegende achtergrond gradient in combinatie met CSS te laten werken, in plaats van de gradient in te laten in javascript. Dit is gedaan met hulp van een codepen van Sanne waarin hij hetzelfde concept gebruikt. Met custom properties de X en Y begin positie van de gradient bepalen en mouse-move eraan verbinden. Samen met Stephan hebben wij het zo laten werken.
```
#gradient {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;

  min-height: 100%;
  z-index: -1;

  background-color: var(--gradientBack);
  background-image:
    radial-gradient(at calc(var(--currentX, 0.5) * 30%) calc(var(--currentY, 0.5) * 80%), var(--colorPearlPink) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 100%) calc(var(--currentY, 0.5) * 50%), var(--colorPearlBlue) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 50%) calc(var(--currentY, 0.5) * 16.66%), var(--colorLavenderSheen) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 100%) calc(var(--currentY, 0.5) * 70%), var(--colorSoftMint) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 66.66%) calc(var(--currentY, 0.5) * 50%), var(--colorHighlightWhite) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 50%) calc(var(--currentY, 0.5) * 160%), var(--colorAccesibilityBlock) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 0%) calc(var(--currentY, 0.5) * 100%), var(--colorGlowShadow) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, 0.5) * 50%) calc(var(--currentY, 0.5) * 200%), var(--colorGlowShadow) 0px, transparent 50%),
    radial-gradient(at calc(var(--currentX, -6) * 20%) calc(var(--currentY, 0.5) * 180%), var(--colorGlowShadow) 0px, transparent 100%);

  background-size: cover;
  background-repeat: no-repeat;
  background-attachment: scroll;
  background-blend-mode: color;
}
```

```
const gradient = document.getElementById('gradient'); // Zorg dat dit element bestaat

let targetX = 0;
let targetY = 0;
let currentX = 0;
let currentY = 0;

document.addEventListener('mousemove', (e) => {
  targetX = (e.clientX / window.innerWidth) * 100;
  targetY = (e.clientY / window.innerHeight) * 100;
});

function animate() {
  // Lerp om huidige waarden richting target te bewegen
  const delayFactor = 0.04; // Hoe kleiner, hoe trager de animatie

  currentX += (targetX - currentX) * delayFactor;
  currentY += (targetY - currentY) * delayFactor;

 gradient.style.setProperty('--currentX', currentX / 100);
 gradient.style.setProperty('--currentY', currentY / 100);

  requestAnimationFrame(animate);
}

animate();
```

Verder heb ik ervoor gezorgt dat de styling van verschillende elementen over de hele pagina consistent werd. In de filter selects, het accesibility menu, de header en de toggle voor list en grid view op de overview en nog een aantal andere punten.


## Week 5
De laatste week heb ik aan een aantal dingen gewerkt. Zorgen dat de home en overview pagina volledig responsive zijn voor alle scherm voormaten kostte vooral veel tijd en dat had ik ook nog niet eerder gedaan, dus dat was ook een goed leermoment. Vooral heb ik veel maat eenheden aangepast om deze responsive te maken. 
Ik heb ook de header een laatste keer aangepast. Eerst had ik deze in een grid op de body gezet, maar dit liet de hele tijd een strook aan de linkerzijde van het scherm, waar de content in de main niet in kon en het dus niet gecentreerd was. De header heb ik dus position: absolute gegeven, zodat de content in het midden van het scherm zat.

## Reflectie
### Samenwerking
De samenwerking van het project ging vanaf het begin eigenlijk wel heel soepel. Wij hebben tijdens de 5 weken geen conflicten gehad en iedereen heeft netjes gedaan wat er van hun verwacht werd. 
Ook heeft iedereen de kans gehad om aan hun leerdoelen te werken en om deze te behalen.

### Leerdoelen
Mijn leerdoelen waren in betrekking tot een paar dingen. Proffessioneel uitziende websites maken, Meer oefenen met javascript, beter leren ontwerpen en meer inbrengen in het ontwerpprocess en eerder hulp vragen bij klasgenoten. 

Ik heb volgens mij aan al mijn leerdoelen voldaan. Ik heb gewerkt aan het ontwerp van de site om het netjes eruit te laten zien en de styling consistent te maken in het hele project. Dit waren elementen die ik heb gebruikt om de pagina er proffesioneel uit te laten zien en ik denk dat ookal het wel beter kan, het wel een goed begin was en goeie oefening was hieraan te werken.

Ik heb ook geoefend met Javascript tijdens het project. Voor de gradient en de accesibility heb ik ermee gewerkt, waarbij ik code zelf heb geschreven en ook bepaalde code heb aangepast om te laten werken voor ons project. Ik weet niet of ik heel veel beter ben geworden in JS, maar ik heb er wel mee geoefend, wat erg fijn was.

In de eerste weken heb ik al mijn doel gehaald voor het ontwerpprocess. Ik heb gekeken naar hoe mijn klasgenoten inspiratie en ideëen opwekten en dit ook geprobeerd. Dit deden ze door op pintrest te kijken, onderzoek te doen naar kleuren, etc. Ik ging zelf kijken naar wat voor site wij aan het maken waren en soortgelijke sites vinden en daar inspiratie van nemen. Ik kwam toen op monopo.london, waar wij veel inspiratie voor hebben meegenomen in ons ontwerp. Iets waar ik blij mee ben, omdat het meteen bewezen heeft, dat ik ook die toevoeging kan doen aan een ontwerp.

Tot slot het leerdoel waar ik waarschijnlijk het minste mee heb gedaan is optijd vragen om hulp bij docenten of klasgenoten. Ik heb wel om hulp gevraagd een paar keer, maar bij sommige dingen zoals de lettergrootte slider heb ik telang gewacht met het vragen om hulp om het werkend te krijgen, waardoor het aan het einde van het project ook niet werkte helaas.

#### Resultaat
In het geheel ben ik erg blij met het ontwerp. Het is redelijk simpel, maar toch past het goed bij het concept van de website. Het was vooral fijn om te horen hoe enthousiast de opdracvhtgeven Yuri was elke keer als wij een voortgangs gesprek hadden met hem en vooral toen hij het eindresultaat zag.

Tijdens deze 5 weken heb ik goed aan al mijn leerdoelen gewerkt en grotendeels behaald en heb ik iets bereikt waar ik heel goed op door kan bouwen.
![image](https://github.com/user-attachments/assets/2aa8c51f-d7bb-494a-a437-e1cd29963c58)
