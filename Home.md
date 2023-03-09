## Week 1 CSS to the rescue

### Wat wil ik gaan gebruiken?

De opdracht waar ik mee verder wil is het bedieningspaneel. Hierbij leken de volgende onderwerpen mij interessant om te onderzoeken:

**3D in CSS:** Iets waar ik zelf heel geïnteresseerd naar ben zijn de mogelijkheden van 3D in CSS. Daarom wil ik kijken of ik dingen zoals animaties en dergelijke kan combineren hiermee.

**Gradients:** Omdat ik Sanne bij zijn voorbeelden veel heb zien doen met gradients wil ik zelf ook eens kijken wat daar allemaal mogelijk mee is.

**Animeren:** Hoewel ik bij FED2 al heb gespeeld met wat animaties wil ik voor deze opdracht kijken of ik CSS animaties nog iets geavanceerder kan uitproberen.

**Nieuwe CSS functies:** Ik wil kijken of ik voor mijn eindopdracht zoveel mogelijk nieuwe en experimentele CSS features kan gebruiken.

### Ideegeneratie

Om ideeën te genereren ben ik wat uit gaan schetsen op papier. Door dit te doen ben ik op de volgende twee ideeën gekomen.

## Week 2 CSS to the rescue

### Experimentjes en foutjes

Deze week heb ik geëxperimenteerd met het maken van een 3D kubus, variable fonts en heb ik geprobeerd met CSS een soort exponentiële groei te maken.

#### 3D kubus

Het eerste wat ik uit wilde zoeken was hoe ik 3D toe kon passen in CSS. Daarom ben ik na de workshop meteen aan de slag gegaan. 

```
section {
 perspective: 20em;
 transform-style: preserve-3d;
}

section ul {
 transform-style: preserve-3d;
}
```

```
/* Front */
section ul li:nth-child(1) {
 transform: rotateY(0deg) translateZ(5em);
}

/* Back */
section ul li:nth-child(2) {
 transform: rotateY(180deg) translateZ(5em);
}

/* Right */
section ul li:nth-child(3) {
 transform: rotateY(90deg) translateZ(5em);
}

/* Left */
section ul li:nth-child(4) {
 transform: rotateY(-90deg) translateZ(5em);
}

/* Top */
section ul li:nth-child(5) {
 transform: rotateX(90deg) translateZ(5em);
}

/* Bottom */
section ul li:nth-child(6) {
 transform: rotateX(-90deg) translateZ(5em);
}
```

Nadat het blokje uiteindelijk stond was ik tevreden, maar ook een beetje geïrriteerd omdat ik best lang bezig was om het blokje goed neer te zetten. Ik heb hem uiteindelijk later bij het maken en animeren van het variable font ook meegenomen, dat is in de gifjes hieronder te zien.

#### Variable font

Na de uitleg van Fasilis over wat hij allemaal had gemaakt ben ik geïnspireerd geraakt en wilde ik variable fonts gaan onderzoeken. Het vette hieraan vond ik dat je het niet alleen bij letters kan laten, maar ook eventueel kan gebruiken om iconen te animeren. Ik neem https://whirlybirdie.com/ als voorbeeld hier. Ergens midden op de website hebben zij een font gemaakt dat alleen uit letters bestaat die je gewoon normaal als een "a" typt maar het een icoontje verschijnt die je zelf aan kan passen. 

Ik heb het helaas uit moeten proberen met een ander font omdat deze gratis was en de rest geld kostte. Ondanks dit vond het wel leuk om mee te spelen omdat ik eigenlijk gewoon 1 font had met alle properties. 

```
/* Fonts */
@font-face {
 font-family: roboto-flex;
 src: url(../fonts/RobotoFlex.ttf) format('truetype-variations');
}
```

Hierbij was er een ding wat anders moest dan bij andere fonts en dat is het format. Het font werkte de hele tijd niet en dat bleek nog aangepast te moeten zodat het geregistreerd staat als een variable font.

```
/* Text */

article h1 {
 font-size: 5em;
 transition: 2s;
 font-stretch: 50%;
 font-variation-settings: 'wght' 100, 'slnt' 0, 'opsz' 16, 'CASL' 0.15;
}

form:has(label:last-of-type input:checked) ~ article h1 {
 font-size: 20em;
 font-variation-settings: 'wght' 900, 'slnt' -12, 'opsz' 248, 'CASL' 0.86;
 font-stretch: 193%;
}
```

Met het bovenste stukje code heb ik geprobeerd om de tekst te animeren doormidel van een radio button. Hierbij gebruikt een variable font ook weer nieuwe properties genaamd `font-variation-settings` waarmee je eigenschappen van het font kan veranderen. Verder nog een `font-stretch` om de tekst wat uit te rekken voor de leuk.

Een ding om voor op te passen is wel dat `font-variation-settings` bij elk font andere properties heeft waardoor het dus per font verschilt op welke manier je ze aanspreekt. https://v-fonts.com/licenses/open-source op de website is goed te zien dat sommige variable fonts met hun eigen aanpasbare properties komen. 

<img src="./img/variable-font1.gif" width="400px" alt="Eerste testje met een variable font">

<img src="./img/variable-font2.gif" width="400px" alt="Tweede testje met een variable font">

#### Exponentiële groei

Een tijdje terug hoorde ik Sanne zeggen dat hij het jammer vond dat er in CSS nog geen manier is om een soort random functie aan te roepen. Hierdoor ben ik benieuwd geraakt of het mogelijk is om een soort formule/random functie is CSS te maken. Hierbij heeft Sanne mee het algemene uitgelegd over hoe hij het deed en liet hij het volgende vuurwerkshow voorbeeld zien dat hij had gemaakt. https://codepen.io/shooft/pen/BaONQmz

Met deze uitleg had ik een goed idee hoe ik het aan moest gaan pakken. Het eerste wat ik uit wilde gaan zoeken was hoe ik met een formule elementen moest gaan positioneren. Het idee hierachter was dan ook dat het niet uit zou moeten maken hoeveel `li` elementen er in de `ul` zouden staan, het moest altijd een mooie cirkel/spiraal vormen.

```
body > ul {
--length: 5;
}

body > ul li:nth-of-type(1) { --index: 1; }
body > ul li:nth-of-type(2) { --index: 2; }
body > ul li:nth-of-type(3) { --index: 3; }
body > ul li:nth-of-type(4) { --index: 4; }
body > ul li:nth-of-type(5) { --index: 5; }
```

Het bovenste stukje is het meest belangrijke van de hele cirkel/spiraal. Hierbij is het variabel in de parent `--length` het aantal child elementen en heeft elk child zijn eigen `--index` nummer. Hierdoor zou in de formule elke child een andere uitkomst krijgen waardoor ze anders komen te staan. Hieronder verschillende testjes die ik heb uitgevoerd met het toevoegen van meer elementen:

<img src="./img/experiment1.png" width="400px" alt="Eerste testje met een formule">
<img src="./img/experiment2.png" width="400px" alt="Tweede testje met een formule">
<img src="./img/experiment3.png" width="400px" alt="Derde testje met een formule">

De kleuren in de foto zijn ook met een formule gegeneerd zodat het de hsl waarde voor elk element anders zou maken. Zoals in de foto hierboven te zien is het dus een soort regenboog geworden.

```
body > ul li {
background-color: hsl(
 calc(150 / var(--length) * var(--index)),
 100%,
 50%
 )
;

transform:
 rotate( calc(360deg / var(--length) * var(--index)))
 translate(
 calc(30vw / var(--length) * var(--index)),
 calc(-1vh / var(--length) * var(--index))
 )
;

}
```

En het onderste stukje zorgt voor het effect waardoor het er als een spiraal uitziet doormiddel van `rotate` en met `translate` worden de elementen exponentieel neergezet soort van.

Iets waar Sanne en Vasilis het vaak over hebben gehad was dat je door iets perongeluk fout te doen, ook iets heel moois kan maken. Dit gebeurde ook bij mij, door ergens perongeluk `*` in plaats van een `/` in te vullen kreeg ik het volgende resultaat.

<img src="./img/bloem.png" width="800px" alt="Foto van soort bloem">

### Wat ga ik volgende week doen?

Volgende week wilde ik wel kijken of ik iets met gradients voor elkaar kan krijgen aangezien daar ook een workshop over ga volgen bij Sanne. Ook heeft Sanne mij iets uitgelegd over hoe je met `index` en andere custom variables een soort formule kan maken dus daar wil ik ook zeker nog iets mee proberen te maken. Wat? Dat moet ik nog even bedenken in het weekend.

## Week 3 CSS to the rescue

### Experimentjes en foutjes

Deze week heb ik start gemaakt aan een vuurwerkshow + bedieningspaneel. Verder was het belangrijkste wat ik wilde onderzoeken deze week of ik een soort random function kon nabootsen met CSS. Hierbij had ik dus een sterrenlucht met willeurig knipperende sterren en een lucht met wolken die van links naar rechts, en van rechts naar links zouden bewegen.

#### Lucht met sterren

Hierbij wilde ik kijken of ik weer met een formule de plaats en de snelheid van het flikkeren van de sterren kon sturen. 

```
main div ul:last-of-type li {
--length: 10;
animation-name: flickering;
),

main div ul:last-of-type li:nth-of-type(1) {
 animation-delay: 0.3s;
 transform: translate(
 calc(13em * var(--index) / 3.7),
 calc(13em * var(--index) / 6.4)
 );
 --index: 1;
}
```

Hierbij ook weer hetzelfde idee als ik had in een eerdere week. Doormiddel van een formule zet ik ze op een ander plek met `transform` en flikkeren de sterren elk op een ander moment met de keyframe hieronder.

```
@keyframes flickering {
 0% {
  opacity: calc( var(--index) * 3.14 / var(--length));
 }
 50% {
  opacity: 0;
 }
 100% {
  opacity: calc( var(--index) * 3.14 / var(--length));
 }
}
```

#### Lucht met wolken

Voor dit experiment wilde ik kijken of ik de lucht met wolken kon animeren met zo'n formule van eerder. Het doel hierbij was dan dat de wolken allemaal anders van elkaar zouden bewegen in snelheid en richting.

```
main div ul:first-of-type li:nth-of-type(1) {
 --index: 1;
 --height: 1vh;
 --timeIndex: 1s;
}
```

Eerst maakte ik voor elk element in mijn ul een paar variabelen waar ik dan later weer mee kon rekenen. 

```
main div ul:first-of-type li:nth-of-type(1n) {
 animation-name: fromLeft;
 left: -20em;
}

main div ul:first-of-type li:nth-of-type(2n) {
 animation-name: fromRight;
 right: -20em;
}

main div ul:first-of-type li {
 margin-top: calc(var(--height) * 4.4);
 
 animation-duration: calc(var(--timeIndex) + 30s);
 animation-iteration-count: infinite;
 animation-timing-function: cubic-bezier(calc(var(--index) / 3), calc(var(-- index) / 8), var(--index), calc(var(--index) / 11));
 animation-delay: calc(var(--timeIndex) + 3s);
}
```

Dit is hoe de elementen uiteindelijk hun waardes toegewezen hebben gekregen.  Omdat elk element een andere `--index` heeft, worden de sommetjes voor elk element weer anders en krijg je dus dat ieder element een andere `animation-delay` heeft. 

### Wat ga ik volgende week doen?

Voor volgende week weet ik nog niet precies wat ik wil gaan doen. Ik wil denk ik kijken wat er allemaal mogelijk is met data attributen, Stefan had dit voor zijn kubus gebruikt en hier ben ik wel verder geïnteresseerd naar. Ook ben ik nog geïnteresseerd in het maken van single div iconen, vooral met gradients. 

## Week 4 CSS to the rescue