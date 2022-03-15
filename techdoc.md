# Technical Document

## Server.js
Bovenaan het server.js bestand worden alle package en externe bestanden aangeroepen. Daaronder wordt het styleModel uit het style.js bestand aangeroepen. Vervolgens worden er 8 nieuwe itemas aangemaakt die in de database geplaatst kunnen worden.
````javascript

styleModel();
// alle ingevulde modellen voor een nieuwe sijlt
const urban = new styleModel({ style: 'urban' , name: 'Urban Photography'});
const landscape = new styleModel({ style: 'landscape' , name: 'Landscape Photography'});
const portrait = new styleModel({ style: 'portrait' , name: 'Portrait Photography'});
const architecture = new styleModel({ style: 'architecture' , name: 'Architecture Photography'});
const bw = new styleModel({ style: 'bw' , name: 'Black and White'});
const aerial = new styleModel({ style: 'aerial' , name: 'Aerial Photography'});
const pet = new styleModel({ style: 'pet' , name: 'Pet Photography'});
const astro = new styleModel({ style: 'astro' , name: 'Astro Photography'});

````
Daarna
wordt er verbinden gelegd met de database doormiddel van de connectDB functie uit het db.js bestand. Daarna wordt de package bordy-parcer ingesteld en de view engine wordt ingesteld.
````javascript
connectDB(); // connect database

app.use(bodyParser.json() );       // to support JSON-encoded bodies
app.use(bodyParser.urlencoded({     // to support URL-encoded bodies
  extended: true
}));
app.use('/static',express.static('static'))
app.set('view engine', 'hbs'); // view engine HBS
app.set('views', 'view');

````
Er wordt op de request van de homepage het profiel.hbs bestand geleden. Ook worden de geselecteerde stijlen uit de database gehaald en komen met behulp van de templating engine op de pagina te staan.
````javascript 
app.get('/',  (req, res) => {
    styleModel.find({}, async (err, styles) => {
        await res.render('profiel.hbs', {
            styleList: styles // data doorgeven. Welke stijlen staan in de database
        })
    })
})
````
````hbs 

        {{#each styleList}} {{! voor elke item in de stijl database}}
            <a href="{{style}}"> {{!maak een link aan naar de stijl pagina}}
                <section class="{{style}}"> {{! maak een section aan met als class de naam van de stijl}}
                    <p>{{name}} </p> {{! een paragraaf met de naam van de stijl}}
                </section>    
            </a>
        {{/each}}
````

Op het versturen van het stijl formulier wordt onderstaande code uitgevoerd. ALs eerst wordt er een variable gemaakt die gelijk wordt gesteld aan 0. Vervolgens wordt er in de database gekeken of de geselecteerde stijl al in de database staat. Als dit niet zo is, en de checkbox is aangeklikt dan wordt de bijbehorden stijl naar de database gestuurd. Ook wordt de aangemaakte variable met 1 verhoogt. Als de stijl niet is geselecteerd of deze staat al in de database dan wordt er een console.log uitgevoerd. Deze functie herhaald zich in totaal 8 keer zodat elke stijl wordt bekeken.
Vervolgens wordt de functie text uitgevoerd. In de functie wordt er gekeken of er een stijl is geselecteerd. Door de variable uit te lezen kunnen we zien hoeveel stijlen er zijn aangeklikt. Als deze variable nogsteeds op 0 staat dan is er dus geen stijl toegevoegd. Op dat moment wordt de gebruiker weer terug gestuurd naar de stijl pagina om een stijl te kiezen. Als er wel een stijl is gekozen dan is de variable groter dan 0 en wordt de gebruiker terug gestuurd naar de home pagina.


```` javascript
let styleCheck = 0; // variable voor het bekijken of er een stijl is aangeklikt

    styleModel.exists({style:'urban'}, async  (err, doc) => { //zoeken voor style urban in de database
        const urbanExist = doc; // variable aanmaken 
        if(urbanExist == null & req.body.urban =='on'){ // als de style nog niet in de database staat en als de checkbox aangeklikt is op submit
            console.log('urban added')
            await urban.save(); // save de urban style naar de database
            styleCheck++;
        }else{
            console.log('urban already in DB or not selected') // console log voor als de stijl al in de database staat of niet aangeklikt was
        }    
    });

    text();

    async function text (){
        console.log(styleCheck)
        if(styleCheck == 0){
            await res.redirect('/style')
        }else{
            await res.redirect('/') 
            console.log("styles were selected")
        }
    }
```` 
Voor de andere pagina's wordt er een functie aangeroepen die staat in het bestand controller.js. Deze functie stuurt op de app.get de data van geuploade images naar de templating engine. Op de app.post optie word er een functie aangeroepen die een image opslaat naar de database. Voor meer informatie hierover kijk onder bij het kopje controller.js.

```` javascript
app.get('/urban', controller.homeUrban) // render de homeUrban functie

app.post('/urban', store.array('imagesUrban', 4), controller.uploadsUrban) //stuur het plaatje naar de database

app.get('/landscape', controller.homeLandscape) // render de homeLandscape funcite

app.post('/landscape', store.array('imagesLandscape', 4), controller.uploadsLandscape) // stuur plaatje naar de database
```` 
Vervolgens bekijkt de templating engine de toegestuurde data en geeft de plaatjes weer.
```` hbs
    <section class="imgGrid">
        {{#each imgAerial}} {{! voor elke image in de database}}
            {{#each this}}
                {{#if imageBase64}} {{! en als de img base64 is}}
                <section class="uploadImgGrid">
                     <img src='data:{{contentType}};base64,{{imageBase64}}' alt="UploadedImage" class="uploadedImage">
                     {{! maak een image aan met als data het contentype, geef vervolgens de base64 code mee}}
                </section>
                {{/if}}
            {{/each}}
        {{/each}}
    </section>
```` 
Aan het einde van het bestand wordt er een functie aangeroepen als er op de delete stijl knop gedrukt wordt. Deze functie kijkt op welke pagina de knop is ingedrukt en verwijderd vervolgens de juiste stijl uit de database.Ook dit gebeurt voor elke stijl en een voorbeeld stukje code staat hieronder.

````javascript
    const petBtn = req.body.pet // request de value van de button die is aangeklikt
    const astroBtn = req.body.astro
    const urbanBtn = req.body.urban
    const bwBtn = req.body.bw
    const aerialBtn = req.body.aerial
    const landscapeBtn = req.body.landscape
    const portraitBtn = req.body.portrait
    const architectureBtn = req.body.architecture
    if(petBtn == 'pet'){ // kijken of de petBtn is aangeklikt
        pet.remove({style: 'pet'}) // haal de pet stijl uit de database
    }
    if(astroBtn == 'astro'){ // kijken of de astro button is aangeklikt
        astro.remove({style: 'astro'}) // verwijder astro stijl uit database  
    }
    if(urbanBtn == 'urban'){
        urban.remove({style: 'urban'})   
````


## Style.js
In dit javascript document wordt een nieuwe database schema aangemaakt. In dit schema komt de informatie over de geselecteerde stijlen. Dit schema wordt gemaakt met behulp van de package mongoose. Onderaan wordt het styleModel geexporteerd om gebruikt te worden in de server.js

````javascript
const mongoose = require('mongoose');

const styleSchema = new mongoose.Schema({  // nieuw model voor alle stijlen
    style: String,  
    name: String,
});

const styleModel = mongoose.model('styles', styleSchema) // maak een model aan voor de stijlen

module.exports = styleModel // export de module voor het gebruik in de server.js
````

## Schema.js
In dit javascript bestand wordt er een nieuwe schema aangemaakt voor het uploaden van een image naar de database. In dit schema moet een filename, contentType en imageBase64 worden meegegeven. Vervolgens worden alle nieuwe modellen geexporteerd zodat deze gebruikt kunnen worden in de server.js

````javascript
const mongoose = require('mongoose')
const mongo = require('mongodb')
const connectDB = require('./db')


const uploadSchema = new mongoose.Schema({ // nieuw schema voor het uploaden van plaatjes
    filename:{
        type: String, // naam van de image
        unique: true,
    },
    contenType:{
        type: String, // contentype: jpg, png, jpeg enz..
    },
    imageBase64:{
        type: String, // hier komt de base64 code
    }
})

// 8 modules voor de verschillende plaatjes zodat de plaatjes niet gemixt worden in de database
module.exports = UploadModelUrban = mongoose.model('imgUrban', uploadSchema)
module.exports = UploadModelAerial = mongoose.model('imgAerial', uploadSchema)
module.exports = UploadModelAstro = mongoose.model('imgAstro', uploadSchema)
module.exports = UploadModelPet = mongoose.model('imgPet', uploadSchema)
module.exports = UploadModelBW = mongoose.model('imgBW', uploadSchema)
module.exports = UploadModelArchitecture = mongoose.model('imgArchitecture', uploadSchema)
module.exports = UploadModelLandscape = mongoose.model('imgLandscape', uploadSchema)
module.exports = UploadModelPortrait = mongoose.model('imgPortrait', uploadSchema)
````

## Multer.js
In dit javascript bestand wordt er een lokale storage aangemaakt voor het uploaden van images. Deze images komen in de map upload te staan. Vervolgens wordt er een filename meegegeven aan de opgeslagen image. Deze functie wordt ook geexporteerd voor het gebruik in een ander bestand

```` javascript
const multer = require('multer')
// set storage
let storage = multer.diskStorage({ // maak een diskstorage aan
    destination: ( req, file, cb) => {
        cb(null, './static/upload') // zet het pad voor de storage neer
    },
    filename: (req, file, cb) =>{
        //returns ext of file, jpg, png, jpep. etc.
        let ext = file.originalname.substr(file.originalname.lastIndexOf('.')) // geef de filename mee
        cb(null, file.fieldname + '-'+Date.now()+ext) // filenaam + de data
    }
})
module.exports = store =  multer({storage:storage}) // exporteer de module voor gebruik in andere bestanden
````
## Db.js
In dit javascript bestand wordt er verbind gelegd met de database met behulp van mongoose. De functie ConnectDB wordt geexporteerd en wordt weer aangeroepen in de server.js

```` javascript
const mongoose = require('mongoose');

const connectDB = () => {// functie voor connectie met de database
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

module.exports = connectDB; // export voor gebruik in server.js
````

## Controller.js
In dit bestand wordt de geuploade image ontvangen en omgezet naar base64, vervolgens in het uploadmodel gezet uit schema.js bestand en uiteindelijk wordt de image opgeslagen in de database. Deze functie herhaald zich in totaal 8 keer omdat dit voor elke stijl wordt gedaan.

```` javascript
const UploadModel = require('./schema')
const fs = require('fs')
const async = require('hbs/lib/async')

exports.homePet = async (req, res) =>{ // deze funcite wordt aangeroepen op de app.get('/pet)
    const all_imagesPet = await UploadModelPet.find() // kijk of er images staan in de database
    res.render('../view/pet.hbs', {imgPet: all_imagesPet}) // geef deze images door naar Handlebars
}


exports.uploadsPet = (req, res, next) =>{ // deze functie wordt uitgevoerd op de app.post('/pet') want de functie wordt al geexporteerd.
    const files = req.files; //request de file

    if(!files){ // als er geen files zijn
        const error = new Error('Please select file') 
        error.httpStatusCode = 400
        return next(error)
    }

    // zet  img om naar base64 encoding
    let imgArray = files.map((file) =>{ // loop over elke file
        let img = fs.readFileSync(file.path) // lees het bestand en stuur de content door in de variable img

        return encode_img = img.toString('base64') // encode image naar base64 code
    })

    let result = imgArray.map((src, index) =>{ // loop over de code voor elke file
        //create object to stare data in mongodb collection
        let finalImg= { 
            filename:files[index].originalname, // geef de filename mee
            contenType: files[index].mimetype, // contentype meegeven
            imageBase64:src // base64 code meegeven 
        }

        let newUploadPet = new UploadModelPet(finalImg) // maak een nieuw item aan voor in de database met de variable van de finalimg 
        return newUploadPet // return de variable
            .save() // save naar de database
            .catch(error =>{ // als er een error komt
                if(error){
                    if(error,name === 'MongoError' && error.code === 11000) // bekijk of er een mongoError is, en als de error code 11000 is
                    return Promise.reject({error: `Duplicated img`}) // dan bestaat het plaatje al in de database. Reject de promise
                }
                return Promise.reject({ error: error.message || `Cannot upload`}) // reject the promise en geef een error message
            })

    });
    Promise.all(result)
        .then( msg => {
            res.redirect('/pet') // redirecht naar de pet pagina
        })
        .catch(err =>{
            res.json(err)
        })
}

````