# Vormpjes maken

Handige grid shortcut
```
place-content: center;
```
combinatie van align en justify

```
inset: value;
```
past margin toe aan alle kanten

### Aspect-ratio

Past zich aan de width van het element

### Box-shadow

Eerst: X
Twee: Y
Derde: Spread/vervaging
Vierde: Kleur
Vijfde: Kleur

### Inset

Inset voor de waardes om een box-shadow aan de binnenkant te zetten

```
box-shadow: inset 5em 1em gold;
```

### Clip-path

Werkt niet goed samen met box-shadow. Handig om er een container om te zetten en die een box-shadow te geven.

```
clip-path: polygon(50% 0%, 100% 100%, 0% 100%, 0% 0%);
```

De eerste waarde is X en de tweede waarde is Y

### Border-radius

```
border-radius: 50% 50% 50% 50% / 50% 50% 50% 50%
```

Werkt ook weer met X voor de eerste rij met waardes en Y voor de laatste rij

# :has()

Werd gepitched als de parent selector. Werkt met elementen en classes.

### Voorbeelden met selectoren

```
h1:has(+ time) {
	color: red;
}
```

Als de time direct na de h1 komt geef de styling.

```
h1:has(~ time) {
	color: red;
}
```

Kijkt naar alle elementen in de parent en zoek naar een time.

```
h1:has(+ p time) {
	color: red;
}
```

Als er een p na komt met een time element erin.

### Met inputs

accent-color is de systeem kleur.

```
body:has(#decor:checked) {
	background-color: red;
}
```


```
body:has(#steen:checked) img{
	filter: grayscale(1);
}
```

Als de button gecheckd is dan word het filter toegepast op  de img in de body

```
body:has(#springen:checked):has(#steen:checked) img {
	// animation
}
```

Check of een andere checkbox al gecheckt is samen met de andere en voeg dan een animatie toe aan de img

### Dropdowns

```
body:has( option[value='red']:checked) {
	background-color: red;
}
```

Als een value van de dropdown is geselecteerd verander de body background

### Lijstjes

```
label:has(:checked):not( label:has(:checked) + label) {
	background-color: red;
}
```

# 3D transformeren

### 3D Kubus 
```
// Scene //
<div>

	// Wrapper //
	<div>
		// Sides // 
		<div></div>
		<div></div>
		<div></div>
		<div></div>
		<div></div>
		<div></div>
	</div>

</div>
```

perspective op de parent, het verdwijnpunt. Hoe groter het getal, hoe verder weg het verdwijnpunt.

```
transform-origin: 50% 50%;
```

Zet het middelpunt, waar hij omheen draait

```
transform-style: preserve-3d;
```

Handig om op elk 3d element te zetten

# Gradients

### Linear-gradient

Op zijn minst twee kleuren

`45deg` gaat met de klok mee

```
background-image: linear-gradient(
	to left bottom,
	blue 50%,
	green 0
);
```

Als je 0 typt begint hij waar het element ervoor eindigd

### Radial-gradient

`closest-side` geef je mee aan wat 100% is

`circle at left` 

```
background-image: radial-gradient(
	circle,
	green 50%,
	red 40%,
	yellow 33%
);
```

Eerst kan je een extra waarde aangeven, daarna kleuren in de gradient die je ook weer waardes kan geven om het aantal ruimte aan te geven.

### Conic-gradient

Schaakbordje maken is nu heel makkelijk

```
background-image: conic-gradient(
	green 25%,
	red 0 50%,
	green 0 75%,
	red 0
);
```

`at 25% 25%` geef je het middelpunt mee aan

`from 30deg at 25% 25%`  draait hem en zet hij hem op die plaats

Als je browser het niet aankan maakt hij de lijnen een beetje pixelig. Dat kan je fixen dor de lijnen een beetje pixelig te maken.

`background-position:` kan je de gradient postioneren als deze groter is dan 100%.

### Meerdere gradients

De eerste gradient die je schrijft ligt bovenop. Met meerdere gradients kan je ook andere  elementen meerdere properties geven.