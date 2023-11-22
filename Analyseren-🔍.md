# Analysefase 🔍

## Custom properties in css
In deze fase onderzoek ik het gebruik van custom properties in css. Ik ga stap voor stap uitleggen wat custom properties zijn, hoe je ze. kunt gebruiken en waarom ze handig zijn.


### Wat zijn custom properties?
Met custom properties, ook wel CSS-variabelen genoemd, kun je waarden definiëren die je op meerder plekken in je css kunt hergebruiken. 

Het zijn net labels waaraan je waarden toewijst. Deze labels kun je vervolgens op verschillende plaatsen in je CSS code. gebruiken. het mooie hiervan is dat als je besluit de waarde van zo'n label te veranderen, die verandering automatisch op alle plaatsen wordt doorgevoerd waar je dat specifieke label hebt gebruikt.

Hierdoor wordt je code flexibeler, makkelijker te onderhouden en begrijpelijker.

### Hoe maak je een custom property?

Je kunt een custom property maken met de '--'(dubbele streepjes) voorvoegsel. Hier is een voorbeeld:

``` CSS

      :root {
       --primary-color: pink;
       --font-size: 16px;
   } 
```
