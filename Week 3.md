## Week 3 CSS to the rescue

### Experimentjes en foutjes

Deze week heb ik start gemaakt aan een vuurwerkshow + bedieningspaneel. Verder was het belangrijkste wat ik wilde onderzoeken deze week of ik een soort random function kon nabootsen met CSS. Hierbij had ik dus een sterrenlucht met willeurig knipperende sterren en een lucht met wolken die van links naar rechts, en van rechts naar links zouden bewegen.

##### Lucht met sterren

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

##### Lucht met wolken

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

