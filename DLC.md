### Analyseren 
***

**De user-story die ik heb gekozen voor dit project is:**
* [Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier](https://github.com/orgs/fdnd-agency/projects/3?pane=issue&itemId=15579255)

### Ontwerpen
***

In de ontwerpfase ben ik begonnen met het schetsen van een wireflow om zo een goed beeld te krijgen van het proces “stekje aanmelden”. Hierbij heb ik gedacht aan verschillende states zoals; het versturen van data, een succes state en mogelijke errors states. 

**Wireflow**

![wireflow-stekje-aanmelden](https://user-images.githubusercontent.com/112861375/226893224-4358f852-6bab-4197-b613-84efbc9084ec.png)

Ook heb ik een breakdown-schets gemaakt waarin ik je de juiste HTML formulier-elementen voor mezelf heb beschreven.

**Breakdown**

![breakdown-stekje-aanmelden](https://user-images.githubusercontent.com/112861375/226893241-6b62606a-b52a-4568-9230-de8215720cea.png)

### Bouwen
***

Voor het opzetten van mijn formulier, ben ik begonnen met het bouwen van de core functionality van mijn website in HTML. Dit met behulp van formulieren en NodeJS en voor het server-side afhandelen van het posten van data. Dit heb ik gedaan met de volgende HTML-code:

```HTML
<div class="plant-facts">
			<h3>Gegevens Stekje</h3>
			<p>Vul hieronder de gegevens van je stekje in.</p>	
				<label for="naam">Naam</label>
				<input type="text" name="naam" placeholder="De naam van je stekje..." value="<%= locals.naam ?? '' %>" />

				<label for="landvanherkomst">Land van herkomst</label>
				<input type="text" name="landvanherkomst" placeholder="Het land van herkomst..." value="<%= locals.landvanherkomst ?? '' %>" />

				<label for="giftig">Giftig</label>
				<input type="text" name="giftig" placeholder="Geef aan of het stekje giftig is..." value="<%= locals.giftig ?? '' %>" />

				<label for="verpotten">Verpotten</label>
				<input type="text" name="verpotten" placeholder="Geef aan of het stekje verpot moet worden..." value="<%= locals.verpotten ?? '' %>" />

				<label for="voeding">Voeding</label>
				<input type="text" name="voeding" placeholder="Geef aan wat het stekje nodig heeft..." value="<%= locals.voeding ?? '' %>" />

				<label for="fotos">Upload een foto van je stekje</label>
				<input type="text" name="fotos" placeholder="..." value="<% locals.fotos ?? '' %>" />
					                                                                       -->
				</label>
				<button id="send-button" type= "submit" value="default">Verzenden</button>
		</div>	
```

Voor het posten van een stekje heb ik de volgende route geschreven in mijn index.js:

```js
// Route voor stekje posten
index.post('/newStekje', async function (req, res) {
  const url = process.env.API_URL + '/stekjes'

  console.log(req.body)

  postJson(url, req.body).then((data) => {
    let newStekje = { ...req.body }

    if (data.success) {
      res.redirect('/')
    } else {
      console.log('Er gaat wat mis')
    }
  })
})

```

### Integreren
***

Voor het integreren heb ik mijn website gecommit en gepusht naar GitHub. Vervolgens heb ik een account gemaakt op het online-platform cyclic.sh. Hier heb ik mijn repository geconnect om mijn website te publiceren. Hierna heb ik mijn website geopend in de browser en gecheckt of alles werkt. Daarna heb ik deze url geplakt in mijn repositroy op GitHub. 

### Testen
***

Om er voor te zorgen dat de functionaliteit voor iedereen toegankelijk is, heb ik mijn werk getest in verschillende browsers en devices.
In de klas hebben we op verschillende devices onze website getest.

**IPod Touch (safari 6)**

Erg grappig om je website te zien op zou verouderde browser, je kunt hier zijn dat de CSS het erg slecht doet op dit device.
![ipodtouch-test-1](https://user-images.githubusercontent.com/112861375/230206789-45ba5f58-c039-4eb1-b578-ce713dee20d9.png) 
![ipodtouch-test-2](https://user-images.githubusercontent.com/112861375/230206799-a750d18d-34be-4a8b-91f0-1e50f0cba09e.png)



**IPhone 5s (safari 12)**

Bij de Iphone 5s viel het mij erg mee! De content liet hij soms half zien, maar de CSS deed het bijna volledig.
![iphone5-test-1](https://user-images.githubusercontent.com/112861375/230206815-97d724fa-d7de-4b8f-9e03-8b11085280d5.png)
![iphone5-test-2](https://user-images.githubusercontent.com/112861375/230206822-6d8cf736-6ec4-41a2-9087-d8369d23e6f6.png)

| **IPod Touch (safari 6)**  | **IPhone 5s (safari 12)** |
| ------------- | ------------- |
| Erg grappig om je website te zien op zou verouderde browser, je kunt hier zien dat de CSS het erg slecht doet op dit device.  | Bij de Iphone 5s viel het mij erg mee! De content liet hij soms half zien, maar de CSS deed het bijna volledig.  |
| ![ipodtouch-test-1](https://user-images.githubusercontent.com/112861375/230206789-45ba5f58-c039-4eb1-b578-ce713dee20d9.png) 
![ipodtouch-test-2](https://user-images.githubusercontent.com/112861375/230206799-a750d18d-34be-4a8b-91f0-1e50f0cba09e.png) | ![iphone5-test-1](https://user-images.githubusercontent.com/112861375/230206815-97d724fa-d7de-4b8f-9e03-8b11085280d5.png)
![iphone5-test-2](https://user-images.githubusercontent.com/112861375/230206822-6d8cf736-6ec4-41a2-9087-d8369d23e6f6.png)  |
