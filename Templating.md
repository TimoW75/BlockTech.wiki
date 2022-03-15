# Templating Engine

Voor mij waren er 3 keuzes tussen templating engines: pug, handlebars en ejs
Ik heb voor deze engine gekozen omdat handlebars gebruikt maakt van html. Andere engine's zoals pug maken weer gebruik van een ander soort html. Als ik pug zou gebruiken zou ik dus nog een andere taal moeten leren. Het verschil tussen handlebars en ejs ligt in het schrijven van de dynamische data die uit de database wordt gehaald. Bij ejs gebruik je de `<%data%>` manier. In handlebars gebruik je `{{data}}`. Uiteindelijk was hier niet zoveel verschil tussen het schrijven van de code. Bij het onderzoek ben ik er echter wel achter komen dat handlebars veel documentatie heeft up hun website. Ook werd Handlebars aangeraden door mijn docent en daarom heb ik uiteindelijk Handlebars gekozen

# Hoe werkt het
Stap 1:
Om Handlebars te instaleren gebruik je 
`npm install handlebars`

Stap 2:
Vervolgens moet je in de server aangeven dat je handlebars gebruikt als de view engine.
```javascript
app.use('/static',express.static('static'))
app.set('view engine', 'hbs');
app.set('views', 'view');
```
Stap 3:
Vervolgens maak je een view bestand aan. Je maakt een file aan met de extentie .hbs.

Stap 4:
Het onderstaande stuk code moet in je server.js bestand staan. Hiermee geeft je aan dat als er naar de pagina style wordt genavigeerd de server de filter.hbs view renderd.
```javascript
app.get('/style', (req, res) => { 
    res.render('filter.hbs')
    res.status(200)
})
```

Stap 5:
Om dan dynamische data te gebruiken in de html code maak je gebruik van dubbele brackets `{{}}`. Een voorbeeld hiervan kan hieronder worden gevonden.

```HTML
{{#each styleList}}
     <a href="{{style}}">
         <section class="{{style}}">
            <p>{{name}} </p>
        </section>    
    </a>
{{/each}}
```