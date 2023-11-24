# Ontwerpfase custom properties

<img width="394" alt="Schermafbeelding 2023-11-24 om 03 31 18" src="https://github.com/Naddybs/look-and-feel-custom-properties/assets/144009698/c2961bcd-2de2-4911-ac98-9de43fd1b584">

# Bouwfase custom properties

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

--secundary-clr-brown: #53241B;
--secundary-clr-ltblue: #478BB3;
--secundary-clr-yellow: #F8C463;
--secundary-clr-green: #F8C463;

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




[Customproperties site](https://naddybs.github.io/look-and-feel-custom-properties/)


<img width="934" alt="Schermafbeelding 2023-11-24 om 10 10 58" src="https://github.com/Naddybs/look-and-feel-custom-properties/assets/144009698/76e9f38f-9d11-4da0-a5c9-2aa23c614878">

<img width="919" alt="Schermafbeelding 2023-11-24 om 10 11 21" src="https://github.com/Naddybs/look-and-feel-custom-properties/assets/144009698/d646a447-9f51-487c-84aa-f4c8e67da443">


<img width="734" alt="Schermafbeelding 2023-11-24 om 10 29 29" src="https://github.com/Naddybs/look-and-feel-custom-properties/assets/144009698/266a4971-078c-4f6e-a031-5456d2f2af54">


<img width="889" alt="Schermafbeelding 2023-11-24 om 10 14 36" src="https://github.com/Naddybs/look-and-feel-custom-properties/assets/144009698/dcdbdeb4-efd7-4593-a1c2-4d04c33aaf63">
