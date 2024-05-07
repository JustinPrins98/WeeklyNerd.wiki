# Nils Binder

## Werk
Nils werkt bij 9elements in Bochum. Nils is een developer en heeft veel ervaring met CSS.

Nils gaf deze week de weekly nerd, naast dat hij de lezing gaf was hij ook gastdocent bij het vak CSS voor één week.

## "We want to control everything on the web"

Na de intro ging nieuws vertellen over de wrapper. De wrapper kan op verschillende manieren gebruitk worden om content te centreren.

Oude manier
```
.wrapper{
max-width: 75rem;
margin: 0 auto;
padding: 2rem;
}
```
Nieuwe manier
```
.wrapper{
width: min(100% - rem, 75rem);
margin-inline: auto;
}

/*dit kan maar is niet echt leesbaar*/
.wrapper{
margin-inline: max(1.5rem, ((100% - 75rem) /2));
}
```

## Figma

Het is handig om designers te vertellen met welke units ze kunnen werken. Met Figma kun je met andere units werken in de dev mode. Niels vertelde welke units beschikbaar waren op CSS. Een hoop van deze units kende ik nog niet.

* dvw/dvh ="viewport width" and "viewport height," 
* ch = character width
* vi/vb = viewport inline direction/viewport-percentage gebaseerd op de browser's standaard viewport size
* lvh/lvb/lvw/lvi = largest possible dimension in block direction
* svh/svb/svw/svi = smallest possible dimension in block direction
* dvb/dvi = depends on device viewport
* lvmin/svmin/dvmin = viewport minimum
* lvmax/svmax/dvmax = viewport maximum
* cqw/cqi/cqh/cqb = query container
* cqmin/cqmax = dynamic sizing of containing element

## Column techniek

Dit is een grid based layout waarbij er kolommen worden gebruikt met de "fr" unit. Hierbij schaalt alles onder elkaar wanneer er geen ruimte meer is. Dit werkt ook andersom als het groter moet worden.
```
.fancy-text{
display: grid;
grid-template-columns: 2fr 3fr auto 1fr;
}
h1{grid-column: 2/4;}
p{grid-column: 3/4;}
```

## Wat vond ik hiervan 

Ik vond het werk van Nils erg interessant omdat hij zichzelf ook een beetje als designer ziet. De verschillende units waren handig om te leren en de column techniek vind ik zelf heel handig. Zijn presentatie was erg fijn waardoor ik goed de aandacht erbij kon houden.

* Column tehcniek
* Units

### Weekly Nerd rating
8/10

