
# Moving Features from JS to CSS & HTML

## The Rule of Least Power
The rule of least power/ kies de programeertaal die het minst kant maar net genoeg is om het doel te bereiken dat je voor ogen heb. Maar waarom zou je The rule of least power toepassen als je ook gewoon veel dingen met Javascript kunt oplossen? Nou Javascript is namelijk het meest breekbaar en kan ervoor zorgen dat je zonder dat je het echt door hebt teveel grote bestanden doorstuurt.

De mensen die browser maken luisteren tegenwoordig veel meer naar wat developers willen. Het web ontwikkeld zich dus in een snel tempo.
Alles wat je bouwt op het web blijft werken. Maar kijk altijd even of er geen betere manier is om hetzelfde te bereiken.

## Custom Toggles
Code om mooie toggles te maken
```html
<label>
  <input type="checkbox"/>
  My awesome feature
</label>
```
```css
input[type="checkbox"] {
  appearance: none; /* Vertel de browser dat je niet de checkbox van het operating system wilt */
}

:checked {}
:checked:before {}

input:focus-visible {
  outline: 2px solid dodgerblue;
  outline-offset: 2px;
}
```

## Data List
```html
<input list="frameworks"/>
<datalist id="frameworks">
  <option>Bootstrap</option>
  <option>Tailwind CSS</option>
  <option>Foundation</option>
  <option>Bulma</option>
  <option>Skeleton</option>
</datalist>
```
Color Selection
```html
<input type="color"> <!-- Voor een cool kleurselectie ding -->
```
```css
color-scheme: dark; /* Voor darkmode styling vanuit de browser */
```
## In-Page Transitions
```css
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: no-preference) {
  /* Smooth scroll experience */
  scroll-margin-top: 100px;
}
```
## Accessibility
```css

@media (prefers-reduced-motion: no-preference) {
  /* Your accessibility styles go here */
}
```
## Positioning
Position fixed element is lastig om mee te werken want die wordt uit je pagina gehaald. Dit maakt stijlen lastig. Position sticky zorgt ervoor dat een element normaal functioneert totdat het bij een bepaalde waarde komt en dan is het fixed.

## Carousels
```css
/* Scroll-snap helpt hiermee */
scroll-snap-type: x or y mandatory proximity;
scroll-snap-align: start end center;
```
## wat vind ik hier van?

Deze lezing van Kilian Valkhof vond ik erg veel informatie. Maar ik vond het wel handig aangezien dit over CSS ging want ik vind het leuk om CSS te gebruiken. Ik vond het nuttig om te zien wat er allemaal met CSS mogelijk was en ook hoe simpel alles te coderen was. The Rule of Least Power vond ik ook een interresant principe want wanneer ik iets in javascript maak raak ik al snel de kluts kwijt, ik heb dus sowieso al de voorkeur om zoveel mogelijk met HTML en CSS te coderen. Misschien komt dit ook omdat ik bar weinig van Javascript begrijp en hier nog veel mee moet oefenen, dus mijn mening hierover kan nog veranderen.

### Weekly nerd rating
7,5/10
