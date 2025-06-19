# Product Biografie - Stephan Kok
## Introductie
Dit is het product biografie van Stephan. Hierin laat ik mijn proces binnen de meesterproef zien. Per week vertel ik wat mijn functie is geweest binnen het team, wat ik gedaan heb en reflecteer ik op mijn progressie en leerdoelen.

## Week 1
Wij zijn begonnen met de opdracht zelf voor ons duidelijk te krijgen. De specifieke opdracht was in het begin namelijk nog wat vaag voor ons idee. <br>
Toen wij eenmaal een beetje een beeld hadden bij de opdracht zijn wij gelijk onderzoek gaan doen naar wat voorbeelden van websites en ontwerpen (van bijvoorbeeld pinterest) die wij allemaal interessant vonden. Ik gaf wat strakke, minimalistische sites op als voorbeeld. (Zie voorbeeld hieronder)


![image](https://github.com/user-attachments/assets/f4f82f5c-86f9-4df1-a184-b8f1a4adf08f)


Ondertussen kregen wij een excel sheet met wat data vanuit de opdrachtgever die uiteindelijk op de site zou moeten komen.
Ik ben gelijk aan de slag gegaan om deze om te zetten naar een JSON bestand die wij ook daadwerkelijk kunnen gebruiken.
Ook heb ik toen de eerste opzet gemaakt met HTML, CSS, Javascript en de indeling van bestanden voor ons project, dit sluit aan op mijn leerdoel ***"Netheid/ Precies"*** omdat ik hiermee hoop dat vast te houden om overzicht te houden.


Toen dit opgezet is heb ik dit doorgenomen met het team en is er een start gemaakt met het ophalen van de data uit de JSON file.
Dit heb ik gedaan met een standaard fetch functie die alle nodige data in een array zet om dat vervolgens als een template in de "Overview" pagina te gooien.
![image](https://github.com/user-attachments/assets/a87ef9a0-7ee1-450d-9cf2-dd8bedc6d725)

**Wat eruit kwam te zien als:**

![image](https://github.com/user-attachments/assets/f29a4857-f703-461c-9ce5-b96f6c043828)

Hierbij ontbraken bij sommige kunstwerken afbeeldingen en bijvoorbeeld een link naar de pagina over de kunstwerken.

### Eerste gesprek met de opdrachtgever
Toen wij ons eerste gesprek hadden met onze opdrachtgever kwam al snel naar voren dat de stijl een stuk abstracter kon en dat er eigenlijk meer kleur in moest. Wij zijn hierdoor gelijk weer onderzoek gaan doen naar andere websites en kwamen al snel op pagina's van musea en andere kunst websites. <br>
Ons uiteindelijk grootste voorbeeld die wij hieruit hebben gepakt was de website van [Monopo](https://monopo.london). Hier zijn wij dan ook op gaan voortborduren.

## Week 2
Deze week lag onze focus op kleuren, leuke effecten en de data beter uitwerken. <br>
Voor de leuke effecten ben ik aan de slag gegaan met de header, hier kwam een teamgenoot met het idee dat wanneer je muis op de header komt een cirkel effect te creëren die elke keer een andere kleur heeft.


![2025-06-1901-28-53-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/b1df6783-51f6-49af-af93-fc4cc7e27b2b)


Als eerste heb ik de kleuren die Dannii uitgezocht had in een array gezet:

![image](https://github.com/user-attachments/assets/91dc6972-d838-4c1f-87aa-9c5e7cc3cce8)

Daarna heb ik de muispositie berekend en gelijk een code geschreven die de kleuren randomised.
Waarna de cirkel op de juiste positie vergroot over de hele header en een willekeurige kleur krijgt.

![image](https://github.com/user-attachments/assets/8ddf873a-ebc0-4d88-8b39-dba4226254b7)


Nadat dit klaar was ben ik verder gegaan met de data die wij gekregen hadden en heb ik hier de nodige data zoals plaatjes en website links handmatig aan toegevoegd.
<br>
Ondertussen waren wij er achter gekomen dat met Liquid werken misschien verstandiger is dus is Dannii bezig geweest om dit om te zetten.

### Tweede gesprek met de opdrachtgever
Ons tweede gesprek was heel positief. De opdrachtgever was heel enthousiast en blij met de keuzes die wij gemaakt hadden met bijvoorbeeld de gradient van Jamie, de detailpagina van Lisa en de effecten zoals die van de header. Wel was hij nog niet heel enthousiast over de kleuren.

## Week 3
Dannii had vorige week alles omgezet naar Liquid maar tijdens het mergen met alle andere branches op vrijdag was heel veel van de website gesloopt. (Dit was te verwachten als je van static HTML, CSS en javascript over gaat) <br>
Ik ben toen maandag gelijk aan de slag gegaan om dit recht te zetten en heb hier helaas een hele dag aan moeten besteden. Uiteindelijk is het helemaal goed gekomen en waren er alleen nog wat kleine styling errors die wij samen zo opgelost hadden.


Uit het gesprek van vorige week kwam ook dat de header toch wat anders moet. Deze was nu nog te aanwezig/groot. Ik heb dit uit handen gegeven aan Jamie. <br>
Dit, samen met Dannii het omzetten naar Liquid, sluit goed aan op mijn leerdoel "Samenwerken". Hierbij had ik aangegeven dat ik het moeilijk vind om dingen los te laten en graag zelf aan de slag ga. Hier ben ik scherper op geweest de afgelopen weken en heb daarom aan hun de opdrachten overgegeven.


Ook was de vraag vanuit de opdrachtgever om zelf de oefeningen, die meegegeven waren bij de kunstwerken, zelf ook uit te proberen om een gevoel te krijgen van hoe deze op de pagina getoond moeten worden. Dit hebben wij dan ook allemaal gedaan en kwamen wij er al snel achter dat er meer nodig zou zijn dan een simpele tekst onderaan de detailpagina.


Als laatste heb ik mij deze week gefocust op de Wordpress kant van de opdracht. Hoe wordt die data in wordpress gezet, hoe haal ik dit op en hoe zetten wij dit op onze eigen website? Helaas kwam ik hier niet helemaal uit mede doordat toch nog niet helemaal duidelijk was wat de opdrachtgever precies vanuit Wordpress wilde.

### Derde gesprek met de opdrachtgever

Tijdens dit gesprek ben ik in gegaan op de wensen van de opdrachtgever betreft wordpress en is dit gelukkig voor mij een stuk duidelijker geworden. Wel waren er wat specifiekere vragen nodig om dit duidelijk te krijgen.

## Week 4
Deze week heb ik mij gefocust op Wordpress en de implementatie hiervan in onze eigen website.


Ik heb meer research gedaan naar de Wordpress Rest API en kwam er achter dat de data niet heel overzichtelijk meegegeven wordt.
Het was de wens van de opdrachtgever om de verschillende kunstwerken allemaal als eigen pagina in wordpress te kunnen zetten. Hierdoor moest ik eerst een template pagina aanmaken met de volgende indeling:

![image](https://github.com/user-attachments/assets/c43919fe-89d1-40f6-bb0f-1a2156745551)


Wat er zo uit zou zien:

![2025-06-1902-45-24-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/1ff6e56f-7bb6-48ca-94bb-93c61f031957)

Hier is te zien dat ik voor en na elk blokje een "|" heb gezet. Dit was nodig om de verschillende elementen na de fetch te kunnen splitten.


Nadat ik de pagina opgesteld had ben ik begonnen met een fetch functie voor alle wordpress pagina's.

![image](https://github.com/user-attachments/assets/9b88cffd-25e4-43f4-be00-281644d423c8)

Hier wordt alleen de nodige data opgehaald en de "troep" weggelaten in de JSON die ik terug krijg.

Vervolgens werd duidelijk dat de inhoud van de wordpress pagina als één lange *string* teruggegeven werd.
Dit moest eerst opgeschoond en gesplitst worden.

![2025-06-1902-13-58-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/1ab9856a-1fbc-44f5-84c8-5f0be97fc8f7)

Ik kon jammer genoeg niet een simpelere manier hiervoor vinden dus is het een hele lange regel code geworden om alles "onzin" eruit te filteren. <br>
Vervolgens is met het splitten alles opnieuw in een array gezet om de losse elementen een duidelijke naam te kunnen geven voor het overzicht:

![image](https://github.com/user-attachments/assets/bebb6cd2-fac5-4c9c-be63-7378077e279a)


Deze array wordt vervolgens gefilterd door een stuk code die Dannii gemaakt heeft en op dezelfde manier als de eerste versie in een template op de pagina gezet.
![image](https://github.com/user-attachments/assets/362570a1-e886-4f61-b1fb-59cfb233973f)

Hierna heb ik een begin gemaakt om dit dynamisch te maken met de detailpagina alleen liep ik hier op de vrijdagmiddag een beetje op vast.

### Vierde gesprek met de opdrachtgever

Doordat ik mij voor dit gesprek verslapen had was ik helaas zelf niet aanwezig maar heeft het team wel aantekeningen gemaakt.
Hieruit kwam naar voren dat hij nog graag een list view zou willen van de aangeboden kunstwerken. (Naast de "thumbnail view" die wij nu hebben)


## Week 5
De laatste week voor de meesterproef. <br>
Hier heb ik mij gericht op het dynamisch maken van de detailpagina en de list view van de verschillende kunstwerken.


Gelukkig werd bij elke wordpress pagina tijdens het fetchen al een ID meegegeven. Deze kon ik mooi gebruiken om op te vragen op de detailpagina om alleen de data van één specifieke pagina te krijgen. Bij het invullen van de data in de overview pagina wordt al een ID toegevoegd aan het link element.

![image](https://github.com/user-attachments/assets/3cc09f80-4a16-4c1b-b9dd-4f06d08244f8)


![image](https://github.com/user-attachments/assets/7048d0e1-f8b8-42e8-b4d1-59ee87474932)


Deze data wordt vervolgens allemaal op dezelfde manier schoongemaakt en opgesplitst in een array.
Ondertussen hebben wij meer afbeeldingen aan de wordpress pagina's toegevoegd om de detailpagina wat meer aan te kunnen kleden.
Ook deze zijn in de array gezet en vervolgens wordt dit allemaal weer op de detailpagina aangevuld met een backup als de extra afbeeldingen niet op de wordpress pagina te vinden zijn.

![image](https://github.com/user-attachments/assets/eb443401-6a93-4b53-960b-5f4deaca2b21)


Nu ik dit werkend heb gekregen ben ik aan de slag gegaan met de list view.
Deze was vrij simpel te maken doormiddel van de "checkbox/radio" elementen. Hiermee kon doormiddel van een zelfde soort code als Jamie had gemaakt voor de "Dark/Light mode" te gebruiken makkelijk een switch maken voor de styling.

![image](https://github.com/user-attachments/assets/3e574d3d-adbb-487f-a647-b35b62ed6a12)

![image](https://github.com/user-attachments/assets/1f874aa3-2654-436c-b9f8-ca2b5c7671b3)
