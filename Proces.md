## Week 1
Aangezien de korte tijd die we voor dit vak krijgen heb ik voor een relatief veilige optie gekozen (enquete opdracht). Ik ben de begonnen met het maken van een wireflow en breakdown schets. Ik heb de beide modellen gecombineerd tot één tekening. Dit is mijn eerste versie van de schets en later in het vak maak ik een Hi-Fi versie van het eindproduct.

<img src='https://github.com/samclarkb/browser-technologies-2122/blob/main/public/images/wireflowBT.jpg' width='750px'/>

Vervolgens ben ik begonnen met het aan de praat krijgen van een eigen server. Omdat we hier met PWA al mee bezig zijn geweest ging dit erg gemakkelijk. Wanneer ik dit gedaan had kon ik beginnen met het maken van de enquete. Ik ben begonnen met het maken van aparte pagina's per onderwerp. Vervolgens ben ik die pagina's gaan vullen met forms. In eerste instantie vond ik de formulieren erg onleesbaar:

<img src='https://github.com/samclarkb/browser-technologies-2122/blob/main/public/images/versie0.9.png' width='500px'/>

Na het toevoegen van fieldset en break rules zien de formulieren er, naar mijn mening, een stuk leesbaarder uit. Ik heb vervolgens ook de requierd property meegegeven aan alle inputs, zodat de gebruiker verplicht is om het formulier volledig in te vullen. Na deze aanpassingen ziet het formulier er zo uit:

<img src='https://github.com/samclarkb/browser-technologies-2122/blob/main/public/images/versie1.0.png' width='500px'/>



Ik heb geprobeerd om de submit buttons te verbergen wanneer de input velden nog leeg staan. Dit heb ik in eerste instantie geprobeerd met de onderstaande code, dit werkt helaas niet 

``` JS

const button = document.querySelector('form button')
const input = document.querySelector('input button')

const enable = () => {
	if (input != '') {
		button.disabled = false
	}
}

const disable = () => {
	button.disabled = true
}

disable()
enable()

```
Na redelijk wat moeite is het me gelukt om de button uitgeschakeld te laten voordat de gebruiker het gehele formulier heeft ingevuld. Alleen raadde Peter Paul mij af om hier gebruik van te maken. Hij pleite dat feed forward niet nodig is voor een positievere gebruikservaring. En aangezien hij hier meer verstand van heeft dan ik zelf, volg ik zijn advies op.

``` JS
const form = document.querySelector('form')

form.addEventListener('input', () => {
	document.querySelector('button').disabled = !form.checkValidity()
})
```



## Week 2 & 3

Ik hoorde verschillende verhalen over dat input type='date' niet op ieder device wordt ondersteund. Na op Can i use te kijken kwam ik er inderdaad achter dat niet het niet overal werd ondersteund. Naar aanleiding van dit probleem heb ik aan Peter Paul gevraagd of er een manier is om HTML elementen af te vangen. Hij vroeg aan mij of ik wist wat er gebeurde op de browser waar input type='date' niet wordt ondersteund. Om eerlijk te zijn wist ik het niet maar ging ik er vanuit dat hij het niet zou doen. Ik heb vervolgens binnen de input de type een willekeurige naam gegeven en tot mijn verbazing veranderd de input gewoon in een input type='text'. 

``` js
<div>
   <input type="asklnmd" name='date1' value="<%= CSS ? CSS.date1 : '' %>" required>
   <input type="date" name='date2' value="<%= CSS ? CSS.date2 : '' %>" required>
</div>
```
Tijdens het testen van mijn app op een oude I pod, kwam ik erachter dat de HTML property 'required' ook niet in iedere browser wordt ondersteund. Wanneer ik op 'volgende' drukte, ging de applicatie door naar de volgende pagina zonder dat ik alles had ingevuld. Hiervoor heb ik een functie in Javascript geschreven. De functie laat een alert met daarin: 'Je hebt nog niet alles ingevuld' zien, wanneer de property required niet is ondersteund.

```js
const empty = () => {
	input.forEach(input => { // Loopt door iedere input
		if (input.value.length == 0) { // als het input veld leeg is
			form.addEventListener('submit', () => {
				alert('Je hebt nog niet alles ingevuld') // Dit krijgt de gebruiker te zien 
                window.location
			})
		}
	})
}
```