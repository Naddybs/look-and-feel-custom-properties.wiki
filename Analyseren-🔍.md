# Analysefase custom properties

## Custom properties in css
In deze fase onderzoek ik het gebruik van custom properties in css. Ik ga stap voor stap uitleggen wat custom properties zijn, hoe je ze. kunt gebruiken en waarom ze handig zijn.


### Wat zijn custom properties?
Met custom properties, ook wel CSS-variabelen genoemd, kun je waarden definiëren die je op meerder plekken in je css kunt hergebruiken. 

Het zijn net labels waaraan je waarden toewijst. Deze labels kun je vervolgens op verschillende plaatsen in je CSS code te herbruiken. Het mooie hiervan is dat als je besluit de waarde van zo'n label te veranderen, die verandering automatisch op alle plaatsen wordt doorgevoerd waar je dat specifieke label hebt gebruikt.

Hierdoor wordt je code flexibeler, makkelijker te onderhouden en begrijpelijker.

### Hoe maak je een custom property?
> stap 1: definieer de custom property

Binnen CSS kan je dus een custom property zetten en die op verschillende plekken weer gebruiken. Het aanpassen van de waarde is hierdoor veel eenvoudiger geworden. Hoe doe je dat nou precies?

Je kunt een custom property maken met de '--'(dubbele streepjes) voorvoegsel.
* --NAAM: WAARDE;


 Hier is een voorbeeld:

``` CSS

      :root {
       --primary-color: pink;
       --font-s: 16px;
   } 
```
In dit voorbeeld hebben ik twee custom properties gedefinieerd, namelijk; **'primary-color' ** en **'font-size'**. Ik heb de :root (pseudo-class) gebruikt om deze variabelen op het hoogste niveau te definiëren, zodat ze in de hele stylesheet beschikbaar zijn.

>  De **`':root'`** selector in CSS is als het "hoofd" van je document, het bepaalt de regels voor het gehele document. Als je daarbinnen iets definieert, zoals een kleur of grootte, geldt dat als de standaard voor de rest van je website. 

> Dus als je bijvoorbeeld zegt `:root { --primary-color: blue; }`, betekent dit dat je overal op je website `'var(--primary-color)'` kunt gebruiken en het zal automatisch de kleur blauw aannemen, omdat de '**`:root'`** het zegt.

### Hoe gebruik je een custom property?
> stap 2: gebruik/ pas de custom property toe

Nu ik de custom properties heb gedefinieerd, kan ik ze gebruiken in de rest van de CSS. voorbeeld:

```CSS

body {
    background-color: var(--primary-color);
    font-size: var(--font-s);
}
```
In dit voorbeeld passen we de achtergrondkleur van de body aan met behulp van de custom property '--primary-color' en de font-size met '--font-s'. Het gebruik van 'var() is essentieel om de waarde van de custom property op te halen.

> 'var()' in CSS is een soort afkorting/vervanging. Stel dat je een kleur hebt die je "primary-color' noemt. In plaats van overal de hele naam van de kleur te schrijven, noteer je gewoon "primary-color". 

> In CSS als je `var(--primary-color)` ziet betekent dit dan eigenlijk > **gebruik de waarde die aan de naam `"--primary-color"` is gegeven**. Het maakt je css flexibeler omdat je dezelfde waarde op meerdere plaatsen kunt gebruiken zonder het telkens opnieuw te hoeven schrijven.
_Het is als een handige manier om te zeggen: gebruik deze specifieke waarde hier"._

### Herhaal stap 1+2 voor andere eigenschappen
> stap 3: herhalen met andere properties

Code voorbeeld:

```CSS
:root {
    --primary-color: pink;
    --secondary-color: blue;
    --font-s: 16px;
    --primary-color-text: black;
    --border-radius: 2px;
    --margin-space: 10px;
}

body {
      background-color: var(--primary-color)
      font-size: var(--font-s);
      margin: var(--margin-space);
}      

h1 {
      color: var(--secondary-color-text)
      margin-bottom: var(--margin-space);
}
```

> In dit voorbeeld heb ik nieuwe custom properties gedefinieerd, deze worden vervolgens gebruikt in de stijlregels van de body- en het h1 element.

Hierdoor wordt niet allen de achtegrondkleur en de tekstgrootte beinvloed, maar ook de kleur van de h1 en marges.` Het gebruik van custom properties maakt het gemakkelijk om consistentie te behouden en aanpassingen door te voeren op één centrale plek `

### Waarom gebruiken we custom properties?
* **Herbruikbaarheid:** Als je dezelfde waarde op meerdere plaatsen in je stylesheet gebruikt, kun je deze waarde als een custom property definiëren(labelen) en overal toepassen.
* **beheersbaarheid:** Als je later de waarde van een eigenschap wilt wijzigen, hoef je dit slechts op één plaats te doen (bij de custom property) in plaats van op meerdere plaatsen in je CSS.

### DRY CSS (Don't Repeat Yourself)

Het principe van DRY houdt in dat je herhalingen in je code minimaliseert. Met custom properties kun je dit principe toepassen door herbruikbare waarden te definiëren en deze op meerdere plaatsen te gebruiken. Hierdoor wordt je CSS korter, overzichtelijker en gemakkelijker te onderhouden.
      
## Integratie van de Funda huisstijl in de livingstyleguide met gebruik van custom properties

Bij het maken van de interface inventory voor onze living styleguide hebben wij geanalyseerd dat Funda's huisstijl zich kenmerkt door een doelbewuste en consistente toepassing van kleuren, typografie  en knopeigenschappen. Hieronder ga ik deze kenmerken verder uitwerken en integreren in een living styleguide met custom properties.

1. Kleurenpalet:

Funda maakt gebruik van een herkenbaar kleurenpalet dat wij hebben overgenomen. Met name oranje, blauw bruin wit en zwart. Dit zijn de hoofdkleuren, verder maken wij gebruik van secundaire kleuren om deze te ondersteunen en grijstinten voor tekst en interface ondersteuning. Elk van deze kleuren dragen bij aan de visuele identiteit van Funda.


In de huidige code van de living styleguide hebben wij de kleuren zo weergegeven in de HTML. Aangezien deze kleuren zich vaker herhalen is het daarom handig om custom properties toe te voegen (DRY). 

> Huidige code
```CSS
<h3 class="colors-h3">Primaire kleuren</h3> 
      <div class="color-sample" style="background-color: #f7A100">
      <div class="color-sample" style="background-color: #FFFFFF;">
      <div class="color-sample" style="background-color: #0071B3;">
      <div class="color-sample" style="background-color: #333333;">

      <h3 class="colors-h3">Secundaire kleuren</h3>
      <div class="color-sample" style="background-color: #53241b">
      <div class="color-sample" style="background-color: #478bb3">
      <div class="color-sample" style="background-color: #f8c463">
      <div class="color-sample" style="background-color: #66ba96">

      <h3 class="colors-h3">Grijstinten</h3>
      <div class="color-sample" style="background-color: #EDEDED;">
      <div class="color-sample" style="background-color: #CCCCCC;">
      <div class="color-sample" style="background-color: #666666;">
      <div class="color-sample" style="background-color: #333333;">
```

hier is een voorbeeld van onze huidige CSS code waarbij te zien is dat dezelfde kleuren herhaalt worden waardoor de code erg lang is.
<img width="500" alt="Schermafbeelding 2023-11-23 om 21 56 58" src="https://github.com/Naddybs/look-and-feel-custom-properties/assets/144009698/11aefc1a-52e4-4262-b37a-ac95b3690ff5">


> Definieer custom properties in ':root'

Ik heb de custom properties gedefinieerd in de ':root' pseudo class. Als je namelijk de custom properties binnen de root pseudo class definieert, zijn ze beschikbaar voor alle elementen in de css bestand. Deze kan je dus overal gebruiken.
``` CSS
:root {
--Primary-clr-orange: #F7A100;
--Primary-clr-white: #FFFFFF;
--Primary-clr-blue: #0071B3;
--Primary-clr-black: #333333;

--secundairy-clr-brown: #53241B;
--secundairy-clr-ltblue: #478BB3;
--secundairy-clr-yellow: #F8C463;
--secundairy-clr-green: #F8C463;

--shades-clr-gray1: #EDEDED;
--shades-clr-gray2: #CCCCCC;
--shades-clr-gray3: #666666;
--shades-clr-black: #333333;
}

```
> Gebruik custom properties in stijlregels

```HTML
<body>
<!-- inhoud van de pagina -->
</body>
```
```CSS
body {
background-color: var(--primary-clr-orange);
}
```

2. Typografie:

Het lettertype Proxima Nova is belangrijk in de Funda Huisstijl. Verschillende varianten worden gebruikt voor diverse tekstelementen, zoals body teksten en koppen.

> Definieer custom properties in de ':root'
```CSS
:root {
--fontfam-body: 'Proxima Nova Regular', sans-serif;
--fontfam-headings: 'Proxima Nova SemiBold', sans-serif;
--font-size-h1: 24px;
--line-height-text: 1.5;
}
```
> Gebruik custom properties in stijlregels

```HTML
<body>
<h1>Funda living styleguide</h1>
<--! inhoud van de pagina -->
</body>
```
```CSS
body {
font-family: var(--fontfam-body);
line-height: var(--line-height-text);
}

h1 {
font-family: var(--fontfam-headings);
font-size: var(--font-size-h1);
}
```
3. Knopeigenschappen

De kleuren van knoppen van funda zijn niet alleen visueel aantrekkelijk, maar hebben ook een strategisch doel gericht op specifieke doelgroepen. De kleuren oranje en blauw hebben elk een specifieke associatie en worden daarom toepasselijk gebruikt. Oranje voor wonen en blauw voor het zakelijke.

> Definieer custom properties in de ':root'

```CSS
:root {
--button-bg-clr-orange: #F7A100;
--button-bg-clr-blue: #0071B3;
--button-txt-clr-white: #FFFFFF;
--button-border-radius: 2px;
}
```
> Gebruik custom properties in stijlregels
```HTML
<button class="orange"> Klik hier</button>
```
```CSS
button.oranje {
background-color: var(--button-bg-clr-orange);
color: var(--button-txt-xlr-white);
border-radius: var(--button-border-radius);
}
```
Door deze stappen toe te voegen, krijg je niet alleen controle over de kleuren en lettertypes, maar ook over andere eigenschappen zoals; 'border-radius', 'line-height' en 'font-size'. Deze custom properties maken het gemakkelijk om consistentie te behouden en wijzigingen door te voeren in de stijl van je website.












