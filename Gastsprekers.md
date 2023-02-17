<details>
<summary>Kilian Valkhof</summary>

Kylian maakt een browser, voor developers om responsiveness mee te maken/testem. De browser heet Polypane. Ook is hij hiernaast lid van het Electron governence team.

Hij wil hardcore developers overtuigen dat je niet zo veel javascript nodigt hebt, en dat veel moeilijkheden die zij ondergaan ook opgelost kunnen worden met CSS. 

Hij staat voor "de wet van de minste macht". Kies de minst krachtige taal waarmee je iets kan implementeren, Javascript kan traag zijn of kapot gaan, CSS en HTML niet, ze zijn declaratief.

Met html en CSS vertel je wat de browser moet doen, en niet hoe zoals met Javascript.

Als je iets hebt geleerd, hoef je het niet opnieuw te leren (voorbeeld jaravascript carrousel). Omdat je het al een keer hebt geleerd sta je niet open voor nieuwere en misschien efficientere manieren.

Chrome en Safari kunnen een oneindig aantal developers betalen om een oneindig aantal features door te voeren. Chrome is hier de voorloper van. Firefox komt dit te kort

### Wat zijn goede features?

##### Custom toggles
Honderden javascript toggles libraries. Het kan ook met html, door het "for" attribuut. 

```
Appearance: none;
```

Deze formcontrol word niet door de browser gerendered, je zegt als het ware ik regel het zelf wel. Nu kan je wel afters en befores gebruiken

```
input:checked {
    border: none;
    outline: 2px solid deeppink;
}
``` 

Dit pseudo element zorgt ervoor dat de checkbox gestyled word als hij aangevinkt word.

Outlines zijn belangrijk, zodat mensen zonder muis weten waar ze zijn. Mensen halen de outline vaak weg. Ook is contrast mode een goede toegankelijkheid functie waardoor kleuren vervangen worden door kleuren die de gebruiker zelf kiest. (niet de kleur die ze zelf instellen in hun Mac systeem dus.)

##### Datalist

Voor een dropdown heb ook weer honderden javascript libraries voor. Dit is makkelijk op de losse met een datalist. In een datalist kan je zelf dingen typen en in een select heb je standaard waarden. 

Color pickers heb je ook in html met  `<input type="color">`

Je kan ook over je gehele browser een kleur pakken met de pipet. Gewoon met html.

```
section {
	color-scheme: dark;
}
```

Veranderd alle elementen naar een dark color scheme versie.

### Complex page transitions

Vroeger zou je een transitie doen met jquery, kan tegenwoordig ook met CSS.

```
section {
	scroll-behavior: smooth;
}
```

De browser bepaald hier zelf hoeveel resources hij gebruikt. Elk browser doet dit anders. CSS variabel kan verwerkt worden in JavaScript.

Voeg dingen zoals animaties toe als optie, en maak het niet de standaard.

```
@media (prefers-reduced-motion) {
  /* styles to apply if the user's settings are set to reduced motion */
}
```

##### Smooth

```
section {
	scroll-margin-top: 2em;
}
```
Geeft margin na het scrollen. Bepaald waar hij moet stoppen met scrollen. Je hebt ook `scroll-padding`. margin en padding hebben allebei hun eigen situaties waarin je het gebruikt, maar de meest voorkomende is margin.

```
:target {
  border: 2px solid black;
}
``` 

Als het element het target is kan je iets doen in css. 

`position: fixed` is lastig te gebruiken. Je kan het alleen nog maar positioneren op basis van je scherm. `position: sticky` is een nieuwe variant, een geupgrade versie. Scrollt mee tot een bepaalde waarde. Ondanks dat hij stopt op een bepaalde waarde, scrollt hij toch wel mee met het parent element.

### Carousels

`scroll-snap-type: x mandatory;`
`scroll-snap-type: x proximity;`

Vertelt waar elementen moeten stoppen tijdens het scrollen/swipen. Start omdat het een logical property is. Een logical propery betekent met de leesrichting mee (waar je begint met lezen).

`scroll-snap-align: center;`

Met javascript kost dit ontzettend veel code en wiskunde. Met de browser zeg je gewoon zet dit in het midden en dan werkt het met dit kleine stukje. Je bespaart dus veel code.

## Lazy loading

Alles wat verder op de pagina staan hoeven iet meteen zichtbaar te zijn en dus te laden. Als je lazy toevoegt aan een afbeelding dan kiest de browser zelf wanneer hij een afbeelding laad. Doe dit alleen niet aan het begin van je website. Werkt in sommige browsers niet op een iframe. 

##### Force downloads

Als je iets forceert gedownload wil laten worden, kan je het download attribuut toevoegen.
```
<a href="/images/example.jpg" download>
```

## Accordions and modals

Details en summary element hebben een native oplossing om een accordion te maken. "open" attribuut zorgt ervoor dat hij standaard open staat. 

```
<details open>  
  <summary>title1</summary>  
  <p>text1</p>  
  <p>text2</p>  
</details>
```

```
li::marker {
    content: '✝ ';
    font-size: 1.2em;
}
```

Zorgt ervoor dat je een pijltje kan vervangen door bijvoorbeeld een icon.

Een summary element heeft geen indicatie dat het klikbaar is. Het mist hierdoor affordance/toegankelijkheid. `:hover` toevoegen kan helpen.

## Dialog

```
<dialog open>
  <p>Greetings, one and all!</p>
  <form method="dialog">
    <button>OK</button>
  </form>
</dialog>
```

Betere versie van een alert of confirm zoals in javascript. In javascript mag je niks anders doen totdat je alert klaar is. Dit kan wel met dialog. in de dialog stop je een form met een method.

`showModal()` modals zitten in de toplayer van de pagina die is nieuw, hier is dus geen `z-index` meer voor nodig. 

In een form kan je buttons een value geven. met javascript kan je een close event aanroepen. en kijken welke button is aangeklikt. Daarom kan je dan vervolgens weer een extra optie na geven zoals een confirmation venster.

## Stop using JS in the future 

### Masonry layout

```
section {
  display: grid;
  grid-template-rows: masonry;
}
```

Is nog experimenteel, maar kan gebruikt worden om een pinterest idee te genereren.

### Selectmenu

Verbeterde versie van het select element

Ieder onderdeel van de selectmenu is apart stylebaar. Dropdown menu is nu stylebaar, en je kan de elementen zelf neerzetten met bijvoorbeeld een grid.

### Container queries

Kijken naar de afmetingen van een element, media queries naar de hele browser

cqw = container query width

### :has()

Element stylen op basis van zijn inhoud. Browser begint aan het einde een css regel met lezen.

```
-webkit-box-reflect: above;
-webkit-box-reflect: below;
-webkit-box-reflect: left;
-webkit-box-reflect: right;
```


</details>

<details>
<summary>Spreker 1</summary>
</details>

<details>
<summary>Spreker 2</summary>
</details>

<details>
<summary>Spreker 3</summary>
</details>