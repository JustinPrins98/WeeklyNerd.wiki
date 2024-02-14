# Fenna de Wilde
Dit gaat grotendeels over react.

## Biografie
- afgestudeerd bij CMD
- Stage bij Build in Amsterdam
- Werkt bij een Noors bedrijf
- Phantom crypto wallet

## Toegankelijkheid

### de stack
NexUS + typescript
Emotion CSS library

### Dingen waar ik op let voor toegangkelijheid
* Focus states
:focus-visible pseudo class regristreet echt alleen wanneer je met keyboard focust.
Design het per element.

* Aria attributes
Aria-label atribuut geeft een label of beschrijvende tekst aan een element. Handig wanneer de zichtbare tekst niet genoeg info bied.

Aria-controls wordt gebruikt om een bedieninfselement te koppelen aan het element dat controlleert. Waardoor screenreaders de verbinging kunnen begrijpen en meer context bieden. Alt property bij img is een beetje vergelijkbaar

Aria-expanded geeft de status aan een element schakelt tussen twee states true en false.

Aria-live attribuut vertelkd de screenreaders om dynamische veranderingen aan te kondigen en kent 3 waardes. Off, polite en assertive.

Aria-atomic gaat vaak gepaard met aria-live.

* Carousel 
Carrousels toegankelijk maken is verschrikkelijk.
Carousel container moet een role="region" of het semantische element section.
Daarnaast moet het ook een aria-roledescription="carousel" hebben en een aria-labelledby of aria-label.

Vermijd het gebruik van li elements in slides.

*Focus guards
<dialog></dialog>

* Kleur contrasten
WAI heeft een kleurcontrast formule gemaakt. 
Lighthouse-audit checkt dit. 
In de dev tool kun je ook inspecteren.
lijnlengte.
max-width: 60ch; is een goede regel lengte. ch is character unit.

* Alt tekst 
Is van essentieel belang.
Correcte semantiek helpt ook erg veel voor screenreaders.

### Wat je nog meer kunt doen
Skip to content button
prefers-reduced-moition
Autoplay moeten gepauzeerd kunnen worden
zelf leren een screen reader te gebruiken.

focus guards, carrousel, aria-atomic daar krijg ik de kriebels van.