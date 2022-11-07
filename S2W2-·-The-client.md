## Layout, Grid en Flexbox
> maandag 3 oktober 2022

We begonnen de week met een talk over het maken van layouts in CSS. 
We werden geïntroduceerd met grids binnen CSS. Een grid heeft een vast indeling. Het bevat marges rondom, gutters wat ruimte geeft aan de modules. Verticale modules noem je een kolom en horizontaal zijn het rijen en er zijn spacial zones die uit individuele en multi modules bestaan.  

De breakdownschets geeft een eenvoudig beeld weer hoe de CSS invloed uitoefent op de live code.   Bij iedere layout staat een breakdownschets die de CSS aangeeft.  Aangezien de HTML overal hetzelfde blijft, heb ik deze alleen bij de eerste layout geimplementeerd.
Nadat vertelt was dat de Advanced layouts optioneel waren, heb ik als nog de eerste tweede opdrachten gemaakt. Bij de derde liep ik vast vanwege de complexiteit van de grid-template.

## Typografie & leesbaarheid
> woensdag 5 oktober 2022

Typografie heeft als onderdeel de tekst met informatie teksueel begrijpelijk te maken voor de lezer. Hierin is het belangrijk de regels tekst niet langer dan tien tot twaalf woorden te maken. Mensen met een geavanceerd taalniveau mag het een langere tekst zijn, maar voor de doorsnee Nederlander is de dit de ideale lengte. Uitlijning van tekst is ook een essentieel item. Wanneer de tekst hoger is dan drie regels, is het fijn als de tekst links lijnend is. Titels of kopjes van maximaal 2 regels mag gecentreerd omdat onze ogen dat nog kunnen handelen. 

Samengevat heeft de standaard instelling voor een normale digitale tekst een `font-size` van 16px (1em) een lengte van 10-12 woorden en een interlinie van een hoogte van 140% ten opzichte van de `font-size`. In code kan de regel lengte worden ingesteld met de volgende CSS code:
`max-width: 30rem / 30em;`.

Aangezien ik voorheen Allround DTP'er en Mediavormgever heb gestudeerd, was dit geen nieuwe informatie voor mij. 

## Code/Design review
> vrijdag 7 oktober 2022

Op de laatste dag van deze week legde we weer de focus op het creëren van clean code. Oftewel een code schrijven in een nette opmaak om zo een estethiek te maken voor andere developers en voor mijzelf. De ingrediënten voor een clean code zijn
* Consistentie, herhalend om een patroon te vormen
* Leesbare code
* Elegante oplossingen
* Uitbreidbaar, dus andere kunnen daarop bouwen
* Verzorgd
* Uitvoerig getest 
* Duidelijke intentie

Om hiërarchie te creëren is het in laten springen van tekst van belang. Twee tot vier spaties of het gebruik van tabs kan al een verschil maken in consistentie en elegantie. Voor links is de naamgeving ook van belang. Bij spaties gaat de voorkeur meer uit naar een min-teken [-] als naar een underscore [_]. Omdat algemeen gezien een link een underscore krijgt tijdens een hover kan de underscore in de naamgeving wegvallen. 

Naamgeving is ook van belang in CSS classes (.) en id's (#). Wees specifiek in het gebruik van naamgeving zodat iedereen in een oogopslag weet waar de code overgaat. Tevens voorkomt het dat meerdere classes met dezeldfde naam worden ingedeeld wat conflicten zou kunnen veroorzaken.

Tot slot werd ook de nadruk gelegd op het gebruik van waardes. In de code bestaan er twee categorieën: absolute- en relatieve waardes. 

Absolute waardes zijn waardes die in de echte wereld overal hetzelfde zijn. 
Onder absolute waardes vallen:
* Centimeters (cm)
* Milimeters (mm)
* Quatter-milimeters (q)
* Inches (in / ")
* Picas (pc)
* Punten (pt)
* Pixels (px)

Relatieve waardes zijn waardes die afhankelijk van het apparaat kunnen verschillen 
Onder relatieve waardes vallen:
* Default font-size (em)
* Default font-size root (rem)
* x-hoogte element font (ex)
* Advanced measure (ch)
* Line height (lh)
* Line height root (rlh)
* Viewport width (vw)
* Viewport height (vh)
* Vieuwport 1% smallest (vmin)
* Viewport 1% larger (vmax)


Deze theorie was mij een klein beetje weggezakt maar door de talk weer opgefrist.
Ik kan mijzelf daar ook in vinden, want zodra ik in de nabije toekomst met een code moet werken dat door een andere frontender in het verleden is ontwikkeld, moet ik ook weten hoe die werkt. Semantiek blijft een belangrijke rol in de frontend wereld.