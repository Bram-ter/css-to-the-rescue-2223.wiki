<details>
<summary>Kilian Valkhof</summary>

# Kilian Valkhof

Kylian maakt een browser, om responsiveness mee te maken. polypain

Hij wil hardcore developers overtuigen dat je niet zo veel javascript nodigt hebt en dat het ook kan met css.

Electron governence team, 

de wet van de minste macht. Kies de minst krachtige taal waarmee je iets kan implementeren. Javascript kan traag zijn kapot gaan, bij CSS en HTML niet. Ze zijn decalratief.

Met css en html vertel je wat de browser moet doen en niet hoe zoals met javascript.

Als je iets hebt geleerd, hoef je het niet opnieuw te leren. (voorbeeld jaravascript carrousel) je staat niet open voor nieuwere en misschien efficientere manieren.

Chrome en Safari kunnen een oneindig aantal developers betalen om een oneindig aantal features door te voeren. Chrome is hier de voorloper van.

### Wat zijn goede features?

##### Custom toggles
Honderden javascript toggles. Het kan ook met html, door het "for" attribuut. 

appearance none, deze vormcontrol word niet door de browser gerendered, (ik regel het wel)

nu kan je wel afters en befores gebruiken

:checked pseudo element ervoor zorgen dat de checkbox gestyled word. :focus-visible is voor mensen met een toetsenbord.

Outlines zijn belangrijk, zodat mensen zonder muis weten waar ze zijn. Mensen halen de outline vaak weg. 

contrast mode is speicale toegankelijkheid functie waardoor kleuren vervangen worden door kleuren die de gebruiker zelf kiest. 

##### Datalist

Hier ook weer honderden javascript librabries voor. Is gewoon een datalist voor.

In een datalist kan je zelf dingen typen en in een select heb je standaard waarden. 

color pickers kan ook in html. input type="color" je kan ook over je gehele browser een kleur pakken met de pipet. Gewoon met html.

color-scheme: dark veranderd alle elementen naar ene dark color scheme versie.

### Complex page transitions

Vroeger zou je een transitie doen met jquery

scroll-behaviour: smooth. De browser bepaald hier zelf hoeveel resources hij gebruikt. Elk browser doet dit anders. Css variabel kan verwerkt worden in JavaScript.

Voeg dit soort dingen toe als optie en maak het niet de standaard. prefer-reduced-motion.

##### Smooth

scroll margin top. Geeft margin na het scrollen. Bepaald waar hij moet stoppen met scrollen. Je hebt ook scroll padding. margin en padding hebben allebei hun eigen situaties waarin je het gebruikt, maar de meeste mensen gebruiken margin.

::target als het element het target is kan je iets doen in css. 

position: fixed is lastig te gebruiken. Je kan het alleen nog maar postioneren op basis van je scherm. position: sticky is een niewuwe variant. geupgrade versie. scrollt mee tot een bepaalde waarde. Ondanks dat hij stopt op een bepaalde waarde, scrollt hij toch wel mee met het parent element.

### Carousels

scoll-snap-type: X mandatory
scoll-snap-type: X proximity

Vertelt waar elementen moeten stoppen tijdens het scrollen/swipen. start omdat het een logical property is. Een logical propery  betekent met de leesrichting mee (waar je begint met lezen).

scoll-snap: center

Met javascript kost dit ontzettend veel code en wiskunde. Met de browser zeg je gewoon zet dit in het midden en dan werkt het met dit kleine stukje. Je bespaart dus veel code.

## Lazy loading

Alles wat verder op de pagina staan hoeven iet meteen zichtbaar te zijn en dus te laden. Als je lazy toevoegt aan een afbeelding dan kiest de browser zelf wanneer hij een afbeelding laad. Doe dit alleen niet aan het begin van je website. Werkt in sommige browsers niet op een iframe. 

##### Force downloads

als je forceert gedoawnload wil laten worden, het download attribuut

## Accordions and modals

details en summary element hebben een native oplossing om een accordion te maken. "open" attribuut zorgt ervoor dat hij standaard open staat. 

::marker zorgt ervoor dat je een pijltje kan vervangen. En dan kan je weer zeggen dat als hij open is, verander het icoontje.

Summary heeft geen indicatie dat het klikbaar is. Het mist hierdoor affordance/toegankelijkheid. Hover toevoegen kan helpen.

## Dialog

Betere alert of confirm zoals in javascript. In javascript mag je niks anders doen totdat je alert klaar is. Dit kan wel met dialog. in de dialog stop je een form met een method. method="dialog"

showmodal. modals zitten in de toplayer van de pagina die is nieuw, hier is dus geen z-index meer voor nodig. 

In het form kan je buttons een value geven. met javascript kan je een close event aanroepen. en kijken welke button is aangeklikt. Daarom kan je dan vervolgens weer een extra optie na geven zoals een confirmation venster.

## Stop using JS in the future 

### Masonry layout

grid-template-rows: masonry

### Selectmenu

Verbeterde versie van het select element

Ieder onderdeel van de selectmenu is apart stylebbaar. dropdown menu is nu stylebaar, en je kan de elementen zelf neerzetten met bijvoorbeeld een grid.

### Container queries

Kijken naar de afmetingen van een element, media queries naar de hele browser

50 cqw = container query width

### :has()

Element stylen op basis van zijn inhoud. Browser begint aan het einde een css regel met lezen.

webkit box reflection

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