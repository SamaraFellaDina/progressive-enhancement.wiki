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

### Analyse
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

## Carrousel
## File upload met preview
