# Analysefase 🔍

## Custom properties in css
In deze fase onderzoek ik het gebruik van custom properties in css. Ik ga stap voor stap uitleggen wat custom properties zijn, hoe je ze. kunt gebruiken en waarom ze handig zijn.


### Wat zijn custom properties?
Met custom properties, ook wel CSS-variabelen genoemd, kun je waarden definiëren die je op meerder plekken in je css kunt hergebruiken. 

Het zijn net labels waaraan je waarden toewijst. Deze labels kun je vervolgens op verschillende plaatsen in je CSS code. gebruiken. het mooie hiervan is dat als je besluit de waarde van zo'n label te veranderen, die verandering automatisch op alle plaatsen wordt doorgevoerd waar je dat specifieke label hebt gebruikt.

Hierdoor wordt je code flexibeler, makkelijker te onderhouden en begrijpelijker.

### Hoe maak je een custom property?

Binnen CSS kan je dus een custom property zetten en die op verschillende plekken weer gebruiken. Het aanpassen van de waarde is hierdoor veel eenvoudiger geworden. Hoe doe je dat nou precies?

Je kunt een custom property maken met de '--'(dubbele streepjes) voorvoegsel. Hier is een voorbeeld:

``` CSS

      :root {
       --primary-color: pink;
       --font-size: 16px;
   } 
```
In dit voorbeeld hebben ik twee custom properties gedefinieerd, namelijk; **'primary-color' ** en **'font-size'**. Ik heb de :root (pseudo-class) gebruikt om deze variabelen op het hoogste niveau te definiëren, zodat ze in de hele stylesheet beschikbaar zijn.

> **`':root'`** in CSS is als het "hoofd" van je document, het bepaalt de regels voor het gehele document. Als je daarbinnen iets definieert, zoals een kleur of grootte, geldt dat als de standaard voor de rest van je website. 

Dus als je bijvoorbeeld zegt `:root { --primary-color: blue; }`, betekent dit dat je overal op je website `'var(--primary-color)'` kunt gebruiken en het zal automatisch de kleur blauw aannemen, omdat de '**`:root'`** het zegt.

