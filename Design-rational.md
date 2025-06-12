
# Design Rationale – AI.AI.AI

## 1. Debriefing
Voor de opdracht hebben wij voorbeeld code gekregen, waarvan wij de structuur moeten aanhouden en de opbouw, maar niet de stijl zelf.
Wij moeten een site maken voor jonge creatieven, waarop zij AI kunst kunnnen ontdekken en ermee kunnnen oefenen. 
De opdrachtgever wilt graag dat met CSS print stylesheets het mogelijk is om geselecteerde pagina's uit te printen. 


### Opdrachtgever:
Lectoraat Responsible It, Hogeschool van Amsterdam

### Opdrachtomschrijving:
Een site maken waarop AI kunst ontdekt kan worden door jonge creatieven en zei kunnen oefenen met het maken van generative art in verschillende vormen. Ook zal de pagina dienen als een plek waar docenten oefeningen en werk vanaf kunnen halen om te delen met hun studenten.


### Randvoorwaarden:
- Wordpress als een headless CMS gebruiken.
- Moet dynamisch werken voor minimaal 10 kunstwerken.
- Presenteren aan de opdrachtgever op 13 juni.


## 2. Probleemdefinitie

### Doelgroep:
De doelgroep is jonge creatieven die willen leren over AI kunst en docenten die hun leerlingen willen laten oefenen met AI kunst en nieuwe vormen van kunst willen laten ontdekken.

## 3. Ontwerp
Hier lichten wij toe wat ons concept is, waarom wij welke ontwerpkeuzes hebben gemaakt, geven wij een overzicht van onze moodboards en prototypen en geven wij aan welke technieken en technologiën wij hebben gebruikt en waarom.

### Concept:
Een pagina met een abstract en tegelijk wel strak en overzichtelijk ontwerp. Veel kleuren in gradients met een nadruk op paars en blauw, omdat deze kleuren staan voor creativiteit, waar deze site erg op gericht is.

### Belangrijke ontwerpkeuzes:
- De achtergrond op alle pagina's is een gradient die met de muis van de gebruiker meebeweegt. Dit bewegende effect is een van de vele micro interacties waar de site vol mee zit. 
- Voor de pagina is Atkinson Hyperlegible gebruikt voor het font. Dit font is ontworpen voor optimale leesbaarheid, voor mensen met een slecht zicht of dyslexie.
- Alle pagina's en interactieve elementen op de pagina's zijn ontworpen om te werken op alle schermformaten. 
- De opdrachtgever wilde geen horizontale header en navigatie, dus de keuze is gemaakt om deze verticaal inklapbaar aan de linker zijkant van het scherm te maken.

### Prototypen/ontwerpen:
Dit is een moodboard van het kleurenpallet waar wij mee zijn gekomen voor het ontwerp. Een voor light en een voor dark mode. De kleuren zijn afgeleidt van kleuren die creativiteit.

<img width="412" alt="Scherm_afbeelding 2025-05-13 om 14 20 08" src="https://github.com/user-attachments/assets/70f3769b-7226-4e25-8dc9-89118152062a" />
<img width="412" alt="Scherm_afbeelding 2025-05-13 om 14 20 01" src="https://github.com/user-attachments/assets/932193e7-cc7f-4aba-abeb-7f5a06a1d3a0" />

Hier is een eerste idee en inspiratie voor de layout van de pagina.

<img width="1096" alt="Scherm_afbeelding 2025-05-13 om 13 26 14" src="https://github.com/user-attachments/assets/cb06e0d6-9440-4c39-8ad9-e74185849c51" />


## 4. Uitleg van de code
In dit gedeelte beschrijven we de technische realisatie van het project. Belangrijk is om de opbouw van de code begrijpelijk te maken voor buitenstaanders en teamleden.

Bij de CSS van de pagina zijn er voor verschillende elementen verschillende stylesheets gemaakt. Deze stylesheets zijn verzameld in een import.css waarmee alle styling in de pagina's geimporteerd wordt.

Er is voor de views gebruik gemaakt van liquid, om zo dynamisch per kunstwerk en kunstenaar de detailpagina te kunnen renderen.

### Technologieën gebruikt:
- Wordpress als headless CMS.
- Liquid - CSS - Javascript.
- CSS print stylesheets


### Structuur van de code:
[Component/functie 1] – [Wat doet het? Waarom is het belangrijk?]

[Component/functie 2] – [Eventuele bijzonderheden of uitdagingen]

Bijzondere technische keuzes of uitdagingen:
[Wat viel op tijdens het bouwen? Wat werkte onverwacht goed of moeilijk?]
