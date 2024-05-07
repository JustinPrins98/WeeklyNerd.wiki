# Fenna de Wilde

## Biografie
 Fenna de Wilde is afgestudeerd bij CMD en heeft haar afstudeerstage bij Build Amsterdam gedaan. Ze heeft veel websites ontwikkeld en vind toegankelijkheid erg belangrijk en neemt dit ook mee naar haar werk. Inmiddels werkt ze voor een groot internationaal Noors bedrijf in Amsterdam.

Een deel van de voorbeelden die worden getoond gaan over REACT, ik heb eerlijk gezegd geen idee wat REACT is maar ik heb de naam vaker voorbij horen komen.

## Toegankelijkheid

Fenna zet de toegangkeleid principes die wij op CMD leren door in haar loopbaan, ondanks dat sommige bedrijven toegankelijkheid niet zo belangrijk vinden.

### de stack
NexUS + typescript
Emotion CSS library
Hier wordt een deel van de stack weergeven die ze gebruikt heeft bij het bouwen van de site Phantom. Ik heb eerlijk gezegd geen idee wat dit allemaal inhoud.

### States

* Focus states
:focus-visible pseudo class registreert echt alleen wanneer je met keyboard focust.
Design het per element.

### Aria

* Aria attributes
Aria-label atribuut geeft een label of beschrijvende tekst aan een element. Handig wanneer de zichtbare tekst niet genoeg info bied.

* Aria-control
Aria-controls wordt gebruikt om een bedieningselement te koppelen aan het element dat controleert. Waardoor screenreaders de verbinding kunnen begrijpen en meer context bieden. Alt property bij img is een beetje vergelijkbaar.

* Aria-expanded
Aria-expanded geeft de status aan een element schakelt tussen twee states true en false.

* Aria-live
Aria-live attribuut verteld de screenreaders om dynamische veranderingen aan te kondigen en kent 3 waardes. Off, polite en assertive.

* Aria-atomic
Aria-atomic gaat vaak gepaard met aria-live.

### Carousel toegankelijkheid

Carrousels toegankelijk maken is verschrikkelijk.
1. Carousel container moet een role="region" of het semantische element section. Daarnaast moet het ook een aria-roledescription="carousel" hebben en een aria-labelledby of aria-label.
2. Vermijd het gebruik van li elements in slides.


### Kleur contrasten en tekst
WAI heeft een kleurcontrast formule gemaakt. Lighthouse-audit checkt dit. In de dev tool kun je ook inspecteren.

### lijnlengte.
max-width: 60ch; is een goede regel lengte. ch is character unit.

* Alt tekst 
Is van essentieel belang.
Correcte semantiek helpt ook erg veel voor screenreaders.

### Wat je nog meer kunt doen
- Skip to content button
- prefers-reduced-moition
- Autoplay moeten gepauzeerd kunnen worden
- zelf leren een screen reader te gebruiken.

## Wat vond ik hier van?

focus guards, carrousels, aria-labels daar krijg ik de kriebels van. Ik heb eerlijk gezegd hier niet iets van mee gekregen omdat ik er niks van snapte. Wel vond het stukjes van alt tekst, lijnlengte en kleurcontrast interessant dit begreep ik namelijk wel en is makkelijk toe te passen. Over het algemeen kon ik deze lezing niet goed volgen, maar dat komt denk ik door mijn gebrek aan kennis. 

( Geschreven 2 maanden later )
Nu ik hier 2 maanden later naar terugkijk, begrijp ik ineens veel meer van Fenna's lezing. Aria-labels gebruik ik op dit moment zelf ook, om de toegankelijkheid van mijn web pagina's te ondersteunen. Het carrousel gedeelte vind ik nog steeds ingewikkeld bij deze lezing.

## Wat ga ik meenemen
* Ik ga mezelf verdiepen in de verschillende aria-labels en kijken of ik ze ook in mijn projecten kan toepassen.
* Ik ga voortaan meer opletten op kleur, lijnlengte, regelengte en toegankelijkheid. 

### Weekly Nerd rating
6/10