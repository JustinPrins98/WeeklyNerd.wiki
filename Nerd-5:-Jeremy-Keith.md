## Declarative design

## Making Music 
Two different approaches
- Mozart ( classical ) very precise
- Miles Davids ( Jazz ) Less precise pure magic

This feels simmilar to the world of programming languages.
-imperative programming ( most languages ) Tell it excactly what to do.
- declarative programming, don't tell the computer excactly what to do, specify the output. SQL for example.

### How does this apply to the www
HTML - declarative ( structuring documents )
CSS - declarative ( your giving suggestions to the web browser )
Javascript - imperative language ( has a lot of power but this comes at a cost )

- declarative language easier to learn and to work with

## Mindset CSS
- Declarative

_"Javascript should only do what only Javascript can do."_ [Client side javascript in the web browser] ~ Jeremy Keith

How to use CSS with a imperative mindset if you want control?
-

Button {
font-size: 16px;
padding-left: 16px;
}

- Give up a little bit of control

Button {
font-size: 1rem;
padding-left: 1rem;
}

-give up more control

Button {
font-size: clamp(1rem,
o,5rem + 0.666vw,
1.5rem
);
padding-inline-start:1rem;
}

CSS functions that give guardrials to the computer.
calc()
clamp()
min() max()
repeat()

_Be the browser's mentor not its micromanager_ ~ buildexcellentwebsite.css

Declarative > imperative?
it depends on what:
- culture of the enviroment were the design is happening.
- design systems 
- Team
- The medium

## Wat vond ik hiervan?

De presentatie van Jeremy Keith was op een mooie locatie en was in het Engels. Vaak vind ik het dan makkelijker om te volgen. De presentatie ging dit keer niet zozeer over code schrijven wat ik erg fijn vond. Dit keer ging het over declarative design en imperative design. Beide dingen kan je eigenlijk op alles toepassen, management, muziek, coderen enzovoort. De presentatie gaf vooral veel stof om over na te denken en het liet mij vooral nadenken over of ik declarative of imperative fijner vind.

### Weekly Nerd rating
8,5/10


