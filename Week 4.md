## Week 4 CSS to the rescue

### Experimentjes en foutjes

Deze week wilde ik verder gaan kijken naar hoe ik iets kan maken met een single div. Ik had Sanne hier al weleens over horen praten. Dit leek mij een leuke challenge omdat ik hier echt bij na moet denken hoe ik CSS so efficiënt mogelijk moet gebruiken. 

Dit was ook een leuke challenge voor mij om gradients en masks beter onder de knie te krijgen.

De eerste single div die ik na wilde maken was een telefoon icoontje van een oude Iphone interface van vroeger. 

<img src="./img/phoneicon.png" width="300px" alt="Telefoon icoon van Iphone">
<img src="./img/myphoneicon.png" width="300px" alt="Mijn uitgewerkte versie">

Deze vond ik in het begin best tricky. De groene achtergrond met strepen lukte mij wel met een `repeating-linear-gradient` hieronder de code daarvoor

```
repeating-linear-gradient(
 -45deg,
 #49AF2C 90%,
 #7AE84F 50%,
 #49AF2C,
 #7AE84F,
 #49AF2C,
 #7AE84F,
 #49AF2C,
 #7AE84F
);
```

Wat ik er moeilijk aan vond was dat er ook een soort `radial-gradient` overheen zat aan de bovenkant, en ik wist niet hoe ik die moest positioneren.

Met de hulp en uitleg van Sanne is het uiteindelijk duidelijk geworden hoe ik hem moest maken. En legde hij uit de je gradients ook kan positioneren met `background-position` en dat je de size ervan aan kan passen om ze uit het scherm te laten vallen met `background-size`. Als laatste toevoeging gaf hij ook nog eens een `box-shadow` voor het schaduw effect aan de binnenkant.

```
radial-gradient(
 at 50% -20%,
 rgba(255, 255, 255, 1) 0%,
 rgba(255, 255, 255, 0.3) 40%,
 transparent 40%
),
background-size:
 350% 100%,
 cover;
 background-position: center;
box-shadow:
 inset .5em .5em 1em #fff6,
 inset -.5em -.5em 1em #7AE84F
;
```

En als laatste heb ik met een before nog het telefoontje neergezet. Dit was een beetje te ingewikkeld met een clip-path, dus gaf Sanne het advies voor een telefoon emoji.

```
main div:nth-child(1):before {
 position: absolute;
 content: '🕽';
 filter: invert(1);
 top: .90em;
 left: 0;
 right: 0;
 font-size: 5em;
 transform: rotate(90deg);
}
```

<img src="./img/cameraicon.png" width="300px" alt="Camera icoon van Iphone">
<img src="./img/mycameraicon.png" width="300px" alt="Mijn uitgewerkte versie">

Voor het tweede project wilde ik een camera icoontje van hetzelfde oude Iphone scherm namaken. Hierbij heb ik weer de hulp van Sanne ingeschakeld aangezien ik totaal geen idee had hoe ik dit aan zou moeten pakken. Daar heeft hij de volgende schets voor gemaakt:

<img src="./img/sanne-schets.png" width="600px" alt="Schets gemaakt door Sanne">

Na zijn uitleg doormiddel van deze schets werd het voor mij al een stuk duidelijker. Ik heb mijn code iets bij moeten werken maar ben uiteindelijk wel trots op het eindresultaat. 

```
main div:nth-child(2) {
 position: relative;

background-image:
radial-gradient(
 at 60% 70%,
 rgba(255, 255, 255, 0.687) 2%,
 rgba(255, 255, 255, 0.301) 20%,
 transparent 0
),

repeating-radial-gradient(
 rgb(98,120,148) 0%,
 rgb(78,104,131) 10%,
 rgb(47, 63, 81) 12%,
 rgb(52,67,82) 13%,
 transparent 14%,
 transparent 16%,
 transparent 18%,
 transparent 19%,
 transparent 21%,
 rgb(47, 63, 81) 23%,
 rgb(78,104,131) 25%,
 rgb(52,67,82) 26%,
 rgb(44,61,77) 27%
),

conic-gradient(
 from -5deg,
 transparent 0%,
 transparent 79%,
 rgba(255, 255, 255, 0.550) 20%
),

repeating-radial-gradient(
 rgb(98,120,148) 0%,
 rgb(78,104,131) 10%,
 rgb(47, 63, 81) 12%,
 rgb(52,67,82) 13%,
 rgb(98,120,148) 14%,
 rgb(44,61,77) 16%,
 rgb(31,49,63) 18%,
 rgb(31,49,63) 19%,
 rgb(78,104,131) 21%,
 rgb(47, 63, 81) 23%,
 rgb(78,104,131) 25%,
 rgb(52,67,82) 26%,
 rgb(44,61,77) 27%
 )
;

box-shadow:
 0em .5em .5em 0em rgb(0, 0, 0);
}
```

De code zelf bestaat uit vrijwel veel gradients en masks. De "single div" zelf bestaat uit gradients die zelf voor de glans en blauwe ringen zorgen. De volgorde van elementen is als volgt: 

- Bovenop komt de gradient voor de glans in de camera rechtsonderin.
- Daarna de blauwe `repeating-radial-gradient` met een paar transparante onderdelen zodat de glans rechtsboven in de lens nog zichtbaar is.
- Daarna de `conic-gradient` voor de glans rechtsboven.
- Dan de originele `repeating-radial-gradient` zodat de transparante onderdelen toch nog blauw blijven.
- Als laatste de `box-shadow` is nog voor de schaduw onder de div zoals in het plaatje staat.

```
main div:nth-child(2):before {
position: absolute;
content: '';
inset: 0;
border-radius: inherit;

background-image:
radial-gradient(
 transparent 2.6em,
 hsl(0, 0%, 16%) 20%
),

conic-gradient(
 from -100deg,
 hsl(0, 0%, 0%),
 hsl(0, 0%, 40%),
 hsl(0, 0%, 0%),
 hsl(240, 0%, 23%),
 hsl(0, 0%, 0%)
 )
;

-webkit-mask:
radial-gradient(
 transparent 2em,
 rgba(255, 255, 255, 1) 0
);

}
```

Dan komt de `:before` die de lens vormt daar hebben de gradients ook weer een volgorde:

- De eerste `radial-gradient` is de zwarte buitenrand van de lens.
- Daarna komt de `conic-gradient` die de binnenste rand van de lens maakt. Deze heeft een glans waardoor het nog meer op een lens lijkt.
- Als laatste komt een `-webkit-mask` met een `radial-gradient` die ervoor zorgt dat er in het midden een rondje uit de `conic-gradient` word gesneden zodat je de blauwe `repeating-radial-gradient` van hierboven kan zien.

```
main div:nth-child(2):after {
position: absolute;
content: '';
border-radius:inherit;
inset:0;

background-image:
linear-gradient(
 hsl(0, 0%, 93%),
 hsl(0, 0%, 53%)
);

-webkit-mask:
radial-gradient(
 transparent 3.2em,
 hsl(0, 100%, 50%) 0%
);

}
```

En als laatste nog de `:after` die de buitenkant van de camera maakt:

- Als eerste een `linear-gradient` die het chrome effect van de camera maakt.
- Als tweede een `-webkit-mask` om net als hierboven een gat in de `:after` te snijden zodat de lens weer zichtbaar is.