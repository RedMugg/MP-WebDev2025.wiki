# liquid
Semantische code waar screenreaders op werken en waar makkelijk doorheen getabt kan worden. 

- Geen div's voor buttons!
- Zorgen dat alle afbeeldingen alt text hebben
- 

# CSS
CSS is verdeeld in verschillende stylesheets vernoemt naar het deel van het project waar het voor gemaakt is. Al deze stylesheets zijn daarna in een import stylesheet gezet en via de importsheet in de html gezet.

Voor de CSS classes en id's is gebruik gemaakt van camel case.
Classes en id's hebben de naam van de functie in de naam voor duidelijkheid en in welk element het zich bevindt.

Bijvoorbeeld:
- headerNavBar
- overViewUl

Bijvoorbeeld:
```
.artistCard {
    width: 400px;

    padding: 20px;


    transition-duration: .3s;
}
```
Geef in de stylesheets met kopjes aan waar de onderstaande code voor is en 4 regels ruimte tussen de verschillende onderdelen.
bijvoorbeeld:
```
/* LABEL */

label {
    padding-right: 0.3em;
}

.inputLabel {
    display: inline-flex;
    flex-direction: row;
    align-items: center;
}




/* INPUT */

input {
    /* appearance: none; */
    border: 1px solid black;
}

input:checked {
    background-color: black;
}

```

De elementen per stylesheet worden geordend op de volgorde van de html, dus:
```
details {
    grid-area: 3 / 2;
    display: flex;
    justify-content: end;
    align-items: center;
}

summary {
    list-style: none;
    cursor: pointer;
    display: list-item;

    font-size: 1.5em;
    font-weight: 300;
}

fieldset {
    border: 0;
    margin: 0.2em 0;;
}
```
Hier is de de detail de buitenste laag, daarbinnen de summary, daaronder de form en daarna de fieldset, etc.

Verder maken wij gebruik van css nesting waar het nodig is.

# Javascript
Voor alle variables in javascript wordt camel case gebruikt

bijvoorbeeld:
```
const storedColorMode = localStorage.getItem('colorMode');
```