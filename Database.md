# MongoDb
Om data van de server op te slaan gebruiken we een database. De database die ik gebruik is MongoDB Atlas. Dit is een gratis database service en is cloud based.Om mij te helpen bij het werken met deze database maak ik gebruik het npm package Mongoose. Mongoose is een MongoDB object modeling tool die gemaakt is om asynchroon te werken. Mongoose helpt bij het versturen en ophalen van de data uit de database.

# Database instellen
Stap 1:
Installeer mongoose met de onderstaande command
`npm install mongoose`

Stap 2:
Installeer de package dotenv. Dotenv zorgt ervoor dat je variable kan aanmaken door een .env file in de root neer te zetten. Deze variable kan je vervolgens aanroepen in jouw bestanden. Dit doen we omdat we het wachtwoord van onze database niet willen uploaden naar Github. De .env file moet dus ook in de gitignore staan.
`npm install dotenv`

Stap 3: 
Haal de connection string op die bij jouw database hoort. Dit doen we door bij onze database op Connect te klikken. Vervolgens klikken we op de middelste optie genaamd connect your application.


<img width="100%" alt="DB Structure" src="https://github.com/TimoW75/BlockTech/blob/main/static/images/dbconnect.png">

Dan komt er een rij code naar voren. Deze code is jou connection string. Een connection string ziet er ongeveer zo uit
```bash
mongodb+srv://(username):<password>@(dbname).uqhbl.mongodb.net/(dbname)?retryWrites=true&w=majority
```
Maak vervolgens in de .env file een variable genaamd `CONNECTION_STRING=(JOUW STRING)`. Vul vervolgens de goede variable in de string in zoals de username, password en database naam.

Stap 4:
Om vervolgens met mongoose een connectie te maken naar de database gebruiken we dit script:
````javascript
const mongoose = require('mongoose');
const connectDB = () => {
    try{
        mongoose.connect(process.env.CONNECTION_STRING,{
            useNewUrlParser: true,
            useUnifiedTopology:true
        });
        console.log('DB - connected')
    }catch(err){
        console.log('error', err)
        throw err;
    }
}

module.exports = connectDB;
````
Na het toevoegen van dit script aan de server.js moet de `connectDB();` functie nog worden uitgevoerd door deze aan te roepen.


Stap 5:
Om vervolgens data naar de database te versturen moeten we eerst een schema en model aanmaken. Een voorbeeld hiervan staat hieronder.
````javascript
const styleSchema = new mongoose.Schema({ 
    style: String,  
    name: String,
});

const styleModel = mongoose.model('styles', styleSchema)
````
Om vervolgens een nieuw object toe te voegen aan de database moeten we een niewe item aanmaken. Dit kan met behulp van de onderstaande code.
````javascript
const urban = new styleModel({ style: 'urban' , name: 'Urban Photography'});
urban.save();
````

# Structuur
Ik heb een database aangemaakt en daar heb ik 9 schema's(folders) aangemaakt. Elk schema hoort bij een bepaalde pagina uit mijn flow. 8 van deze pagina's zijn bedoeld om foto's te upload via base64 code en 1 pagina is bedoeld om alle geselecteerde stijlen op te slaan. Zie de afbeeldingen hieronder voor de structuur.

<img width="100%" alt="DB Structure" src="https://github.com/TimoW75/BlockTech/blob/main/static/images/diagram.png">
<img width="100%" alt="DB Structure" src="https://github.com/TimoW75/BlockTech/blob/main/static/images/dbstructure.png">
