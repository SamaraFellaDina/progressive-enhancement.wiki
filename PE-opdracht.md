# Welke compomenten ga je maken?
* [Veelgestelde vragen]()
* [Carrousel]()
* [File upload met preview]()

Deze doorloop je in de volgende stappen:
1. Eerst bouw je de core functionality van je website in HTML, zo nodig met server-side rendering. De content layer.
1. Daarna voeg je CSS toe voor feedback voor de gebruiker en om de huisstijl toe te passen, de presentation layer.
1. Tot slot voeg je met CSS en JS extra enhancements toe om de User Experience te verbeteren.

Dit stappenplan ga je per component langs:
1. Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen.
2. Schets het component en de interactie 
3. Laag 1: Onderzoek welke HTML je voor de _core functionaliteit_ nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).
4. Test deze HTML versie op verschillende browsers en devices.
5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.
6. Test deze “enhanced” versie op verschillende browsers en devices.
7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, `@supports` en feature detection.
8. Test deze “enhanced” versie(s) op verschillende browsers en devices.
9. Documenteer je experiment.

## Veelgestelde vragen
Hier moet je een dropdown menu maken waarin informatie zit verstopt.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/e3f35872-287b-41e2-b980-6c465e487fe7)


### 1. Beschrijf in eigen woorden wat dit component is
Wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen. Met deze functionaliteit kan je door te klikken meer informatie te zien, in het voorbeeld wordt het gebruikt als FAQ. Je kan deze functionaliteit gebruiken om bijvoorbeeld vragen te weergeven en door te klikken meer informatie te zien erover. Dit kan fijn zijn om zo veel informatie te verbergen als het niet erg relevant is meteen. 

#### Hoe zou de code van dit component in elkaar zitten? 
Hoe maak je een dropdown met `html`? Wanneer je naar de code kijkt, zie je al een aantal dingen die worden verklapt. 

* het `<detail>` attribute kan mee helpen bij het maken van een dropdown menu. In de code staat al een voorbeeld met de video die is meegegeven.

```html
<details open>
	<summary>Demo video</summary>
	<video src="assets/faq.mp4" width="765" height="769" controls muted loop>
		<a href="assets/faq.mp4">assets/faq.mp4</a>
	</video>
</details>
```

* `<details>`: Laat aan de `html` zien dat het over een dropdown menu gaat. 
* `<summary>`: Laat zien dat het de titel is van het dropdownmenu.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/0a17b958-3d91-4cf3-87c2-296e4efb9df2)

### 2. Schets het component en de interactie 

![Untitled_Artwork 1 2024-03-28 09_57_13](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/87f09e81-e46d-45b2-a34e-2f9237495ca5)

### 3. Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt
Maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).

![Untitled_Artwork 2024-03-28 09_59_58](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/83cd44db-3576-407b-aef5-fe922b2e2a0a)


### 4. Test deze HTML versie op verschillende browsers en devices.
Ik had gekeken naar het `<detail>` element, hierbij stond dat het door een aantal browsers niet wordt ondersteunt

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/b1ac053b-94b5-40ff-8390-2e98abb2846a)

Ik ging dus kijken via Browserstack wat er zou gebeuren met de code. Hier kan je nog een duidelijke tekst zien met alle inhoud erin.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/0ded403c-f0bb-4511-b484-0de1745f001b)


### 5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/9e7cbf43-346c-4dc5-9f4d-4b4c709f1fd5)

### 6. Test deze “enhanced” versie op verschillende browsers en devices.

#### Windows 8, opera v16

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/56a47a6c-bffd-46b7-bf16-704a5b7f7fbf)

#### Wat valt er op?
De kleuren die ik op `css` heb meegegeven worden niet gerefereerd, dus daarop moet nog een `fallback` komen.

```css
li details[open] {
	border: none;
	background-color: green;
	background-color: #66E5BF;
	background-color: var(--green);			
}

li:nth-child(3n +1) details[open] {
	background-color: green;
	background-color: #66E5BF;
	background-color: var(--green);			
}

li:nth-child(3n +2) details[open] {
	background-color: purple;
	background-color:#A675F5;
	background-color: var(--purple);			
}

li:nth-child(3n +3) details[open] {
	background-color: yellow;
	background-color:#FFFC86;
	background-color: var(--yellow);			
}
```


## Carrousel
### 1. Beschrijf in eigen woorden wat dit component is
Dit compoment is bedoelt om op een speelse manier informatie te communiceren met de gebruiker d.m.v slides. Dit kan worden gebruikt om recensies, beoordelingen of bepaalde punten door te geven.

### 2. Schets het component en de interactie 

![Untitled_Artwork 2024-03-30 11_11_01](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/c28e4698-dd7c-43c4-a3fa-015ecffb32ef)

### 3. Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt
Maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).

![Untitled_Artwork 1 2024-03-30 11_11_02](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/2c11b9a9-ad0d-491f-adb2-ee1c07387507)

### 4. Test deze HTML versie op verschillende browsers en devices.
Eens kijken of deze elementen in het algemeen goed worden ondersteund

#### `<q>`

Dit wordt niet overal ondersteund, dus wil ik gaan kijken wat er gebeurd als ik dit open in een browser

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/291b7632-0fbd-4842-a949-f77f47f91248)

Ik verwacht dat dit nog steeds wordt weergeven als een tekst, maar dat gaan we even bekijken

#### `<blockquote>`
Het was beter om een `blockquote` te gebruiken ipv een `p`, dus heb ik gekeken of dit wellicht goed is voor browsers

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/077735ad-1c32-4c35-b050-be65b73221bd)

Hier kan je zien dat het over het algemeen gewoon goed werkt, alleen bij Opera zou het misschien raar werken, dus hoe zou dat eruit zien? Wanneer je de browser opent, laat hij de tekst gewoon zien. 


#### testen op browsers
Ik ga ook testen op verschillende browsers, om te kijken of de data duidelijk overkomt.

##### Mac OS Safari

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/f05e8777-84c0-474e-be1d-e19b1e1e8c85)

##### Windows 8, opera v16

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/96d351a0-8715-495e-a90d-6d6b10ee17cc)


### 5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.
Na het te hebben getest, viel me al op dat de kleuren niet altijd meekwamen. Dat heeft er mee te maken dat sommige browsers geen custom properties of HEX colors ondersteunen, dus heb ik hiervoor een fallback gemaakt

```css
.button button {
justify-content: space-between;
display: flex;	
padding: .6em;
font-size: 1em;	

color: var(--green);
color: green;
color: #66E5BF;

background-color: darkblue;
background-color: #050542;
background-color: var(--blue);
```

Zo zorg je ervoor dat de kleuren wel simpelweg meekomen met de uiting, ondanks dat het des noods een beetje afwijkt van de huisstijl.

### 6. Test deze “enhanced” versie op verschillende browsers en devices.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/58263405-8ee8-414a-8b4c-b6b594a4318c)

Hier gaat er iets mis, namelijk het is te small

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/396bdab5-3d3f-4cf9-bbca-91a179717305)

Hier ziet alles er prima uit



## File upload met preview
### 1. Beschrijf in eigen woorden wat dit component is
Met dit compoment kan je bestanden importeren en uploaden. Dit kan bijvoorbeeld handig zijn als je een post wilt uploaden (denk dan bijvoorbeeld aan Youtube of Facebook.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/8fe91f1a-c5ce-4ac2-bffc-e1e2360ff0ba)

Met dit compoment kan je dus foto's (of andere bestanden) uploaden voor een bepaald gebruik.

### 2. Schets het component en de interactie 

![Untitled_Artwork 1 2024-03-31 09_42_44](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/3677c1df-69d2-4f95-98ed-f6c892e9c9ad)


### 3. Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt
Maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).

![Untitled_Artwork 2024-03-31 09_42_44](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/fb7825f0-ae36-4e90-8294-dbec72fd32e6)


#### Wat kan op andere browsers?
Ik ga kijken of alle code die ik zojuist heb omschreven ook makkelijk wordt gebruikt op andere browsers.

##### `<input type="file">`

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/48ff074d-1a7c-4e49-85fe-ef8173e09bb6)

Er wordt aangegeven dat verschillende onderdelen on combinatie met deze lap code niet helemaal zou kunnen werken, alleen wordt er niet aangegeven of deze code wel goed werkt op andere browsers, dus dat gaan we dan even testen. 





### 4. Test deze HTML versie op verschillende browsers en devices.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/f8fd8fc9-3000-463c-ba17-ff8c28b8b8b8)

Zonder de toegepaste `css` ziet het er zo uit op mijn eigen browser, nu eens kijken hoe het eruitziet op andere browsers

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/a54533f5-836f-4642-ae6b-0f06e3d5b821)

Na meerdere browsers uit te proberen kreeg ik steeds deze meldingen. Dus ga ik kijken op modernere browsers

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/c24d86b6-d94b-4dc8-9125-3327b334106f)

Na wat uitproberen, kwam ik een browser tegen die het wel deed. Dit is een nieuwere versie van firefox

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/a3d50fd0-fa19-4ba2-a0c6-bef060b68198)

Maar ik kreeg ook vaak dit soort meldingen



### 5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/d5e5f5a1-35ac-4e62-b3f4-5ef509107ba0)

### 6. Test deze “enhanced” versie op verschillende browsers en devices.

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/d141e1d5-ee00-45e8-a9b7-588b8ae66f1f)

Bij andere browsers pakt die de data niet op 

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/eb2a20e1-d93b-4589-8261-f5dd6d47be3b)

Maar de vormgeving ziet er prima uit, alleen pakt hij de button niet zo goed als ik had gedacht. 


### 7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, `@supports` en feature detection.
Ik had de code gemaakt waarbij je de foto ziet wanneer je het importeerd

![image](https://github.com/SamaraFellaDina/progressive-enhancement/assets/144009778/7a56e58e-5a72-4374-9e70-833ae768aaa2)

```js
const fileInput = document.getElementById('file');
const imageDisplay = document.getElementById('file-display');
const imageDisplayShow = document.getElementById("file-display-show");
const style = "url('')"; 

// Set initial background image
imageDisplay.style.backgroundImage = style;

fileInput.addEventListener('change', function(event) {
	const file = event.target.files[0];
	const reader = new FileReader();

	reader.onload = function(e) {
		const fileURL = e.target.result;
		// Update the background image of the imageDisplay element
		imageDisplay.style.backgroundImage = `url('${fileURL}')`;
		// Update the src attribute of the imageDisplayShow element
		imageDisplayShow.src = fileURL;
		// Update the style variable with the new background image URL
		// Trigger a custom 'imageUploaded' event
		const imageUploadedEvent = new Event('imageUploaded');
		imageDisplay.dispatchEvent(imageUploadedEvent);
	};

	reader.readAsDataURL(file);
});

// Listen for the custom 'imageUploaded' event
imageDisplay.addEventListener('imageUploaded', function(e) {
	console.log('Image uploaded');
	// Additional actions you want to perform when an image is uploaded
	// For example, you can show/hide elements, perform validation, etc.
});
```




