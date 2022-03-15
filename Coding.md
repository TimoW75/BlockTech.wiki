# Coding Standards

Coding standards zijn richtlijnen die worden gebruikt voor het schrijven van code. Deze principes helpen met de begrijpbaarheid en leesbaarheid van de code. Om ervoor te zorgen dat mijn code ook nog begrijpbaar is na een aantal weken ga ik voor mijzelf regels instellen.

# Mijn coding standards

Als eerste heb ik gekeken naar variables. Om ervoor te zorgen dat variables voor mij ook nog duidelijk zijn na een lange tijd heb ik een paar regels gemaakt voor mijzelf

* De variable moet een beschrijvende naam hebben.
* Alle variable moeten dezelfde soort layout hebben. In dit geval gebruik ik Camlecase.

Een voorbeld vanuit mijn code staat hieronder
````javascript
const uploadSchema = new mongoose.Schema({
    filename:{
        type: String,
        unique: true,
    },
    contenType:{
        type: String,
    },
    imageBase64:{
        type: String,
    }
})


module.exports = UploadModelUrban = mongoose.model('imgUrban', uploadSchema)
module.exports = UploadModelAerial = mongoose.model('imgAerial', uploadSchema)
module.exports = UploadModelAstro = mongoose.model('imgAstro', uploadSchema)
module.exports = UploadModelPet = mongoose.model('imgPet', uploadSchema)
````

Ook heb ik ervoor gezorgd dat mijn server.js bestand zo overzichtelijk mogelijk is. Dit heb ik gedaan door lange functions in een apart js bestand te zetten in de map controller. Zo zorg ik ervoor dat mijn server.js zo overzichtelijk mogelijk is. Hieronder staat een voorbeeld van een stukje code uit mijn server.js. Bij alle 4 wordt er een functie aangeroepen uit een apart bestand. Zo blijft de code voor mij overzichtelijk en als er dan ergens een fout zit dan kan ik makkelijk de functie terugvinden.
```` javascript
app.get('/aerial', controller.homeAerial)

app.post('/aerial', store.array('imagesAerial', 4), controller.uploadsAerial)

app.get('/pet', controller.homePet)

app.post('/pet', store.array('imagesPet', 4), controller.uploadsPet);
````

Hetzelfde heb ik gedaan met mijn css. Ik maak gebruik van de build tool SCSS en ik voor elke pagina een apart scss bestand aangemaakt zodat ik makkelijk de styling kan terugvinden die bij de pagina hoort. Wel heb ik een bestaand genaamd algemeen.scss . Hierin staat de algemene styling zoals variable en grid layout.
