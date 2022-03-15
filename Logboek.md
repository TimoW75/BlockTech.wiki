

# Week 1


## Project tech
* Ik heb deze week een concept bedacht en onderzoek gedaan naar de doelgroep
* 5 Job stories gemaakt
* Job storie uitgekozen en een bijbehorden requirement list gemaakt
* Wireframe gemaakt
* Github repository aangemaakt 
* Linux substysteem aangezet en de UBUNTU en Bash Shell geïnstalleerd


## Back-end
* Package.json aangemaakt.
* Index.js aangemaakt.
* Npm geïnstalleerd.
* Nodeman geïnstalleerd.
* Run script gemaakt voor de server.
* Server werkend gekregen.
* .gitignore aangemaakt.
* Packages gezocht die helpen bij mijn feature.
* Boilerplate geïnstalleerd.

Boilerplate
* installeren van npm via de terminal
* Node installeren
* `npm init` maakt package.json. Standaard boilerplate hieronder.
````json
  "name": "my_package",
  "description": "",
  "version": "1.0.0",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/monatheoctocat/my_package.git"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/monatheoctocat/my_package/issues"
  },
  "homepage": "https://github.com/monatheoctocat/my_package"
````

* Installeren van een package met `npm install (package)`.


## Front-end
* Lezen over Progressive Enhancement.
* Uitleg en lezen over JavaScritp ES6.
* Oefen opdracht van ES5 to ES6.
* Nadenken over progressive enhancement in eigen feauture. Voor meer informatie kijk onder [Progressive Enhancement](https://github.com/TimoW75/BlockTech/wiki/PE).

# Week 2


## Project tech
* Leren over markdown en een structuur gemaakt voor mijn readme.
* Onderzoek naar templating engines terug te vinden op de pagina [templating](https://github.com/TimoW75/BlockTech/wiki/Templating).
* Werken met git
* Onderzoek naar licenses

Mardown onderzoek naar populaire repository's
Ik heb hier gekeken naar populaire repository's van bijvoorbeeld FontAwesome en express. Ik heb gekeken naar hoe de readme is gestructureerd en mijn bevindingen staan hieronder.
* Github buttons met de npm versie en downloads per maand.
* Voorbeeld code.
* Hoe te instaleren.
* Wat is de feature.
* Docs & Community links.
* Quick start guide.
* Wie zijn de makers.
* Bronnen die zijn gebruikt.

Ook heb ik gekeken naar zo genoemde community files. Deze files hebben informatie voor de community.
* COLLABORATION: Wie heeft er geholpen.
* LICENSE: Wat is de license van het project.
* CHANGELOG: Wat is er vanderd met de update.
* CONTRIBUTION: Wat kan je doen om de feauture te helpen.

Ook hebben we onderzocht wat voor licenses er worden gebruikt. Ik ben verschillende licenses tegengekomen.
* MIT
* ISC
* Unlicensed
* GPLv2
* Apache


## Back-end
* Maken van verschillende soorten routes met app.get.
* Instellen van een poort met app.listen.
* Installeren van een templatin engine. Mijn keuze staat gedocumenteerd op de pagina [templating](https://github.com/TimoW75/BlockTech/wiki/Templating).
* Dynamisch een stukje data ingeladen in de templating engine.
* Package installeren dat bij jouw applicatie past

Als package had ik ervoor gekozen om match-sorter te installeren. Deze package helpt bij het filteren van items in een string.

## Front-end
* Werken aan HTML en SCSS.
* Onderzoek naar web api's.


# Week 3


## Project tech
* Deze week heb ik mijn scherm design afgemaakt in Handlebars samen met de css in scss.
* Geleert over linters en formatters 

Ik heb deze week in Handlebars mijn schem design afgemaakt. Ik was begonnen met het schrijven van css totdat we informatie over build tools kregen. Ik heb ervoor gekozen om scss te gebruiken. Voor meer informatie zie [build tools](https://github.com/TimoW75/BlockTech/wiki/buildtool). 

Ook hebben we geleerd over linters en formatters. Ik heb van beide 1 geïnstalleerd en ben hier mee aan het werk geweest. Voor meer informatie zie [linters](https://github.com/TimoW75/BlockTech/wiki/Linters). De linter werkt bij mij alleen niet helemaal aangezien ik gebruik maak van veel verschillende bestanden. Als ik deze modules dan exporteer en in een andere bestand gebruik dan geeft EsLint de error: "(name) not defined". Dit doet EsLint omdat deze variable niet in dat bestand wordt aangemaakt.

## Back-end
* Uitleg over body-parser en multer en het installeren van deze packages.
* Uitleg over MongoDB Atlas en het maken van een account.
* Maak een cluster aan in MongoDB.
* Maak een database in MongoDB.
* Maak een schema en model.
* Een nieuw model opslaan in de database.

Deze week hebben we uitleg gehad over body-pasrser en multer. We hebben een test formulier gemaakt met de app.post methode en data uit een formulier opgehaald. 


## Front-end
* Opdracht Progressive Enhancement gemaakt in codepen.
* Uitleg over hoisting en scope.
* Zelfstandig gewerkt aan html/scss/js voor de feauture.


# Week 4

## Project tech
* Kleur thema's geïnstalleerd voor VSCode
* Icon thema's gedownload
* Onderzoek gedaan naar deployment
* App live gezet op Heroku

Deze week heb ik onderzoek gedaan naar verschillende thema's en icon packs voor VSCode. Meer informatie is te vinden bij [text editor](https://github.com/TimoW75/BlockTech/wiki/TextEditor).
Ook hebben we onderzoek gedaan naar wat een deployment service is en verschillende services bekeken. De onderzoek staat onder [deployment](https://github.com/TimoW75/BlockTech/wiki/Deployment).
Aangezien ik tegen problemen aanliep op Heroku heb ik al mijn dev-dependencies moeten verwijderen en deze onder de dependencies neer moeten zetten.

## Back-end
* Opdracht data versturen, update en ophalen van de database naar de templating engine.

Ik heb deze week na de les zelf meer onderzoek gedaan naar het toevoegen van plaatjes in de database. Ik ben er achtergekomen dat dit kan met behulp van Multer. De code hieronder slaat een plaatje lokaal op in de map upload. 
````javascript
const multer = require('multer')
// set storage
let storage = multer.diskStorage({
    destination: function( req, file, cb){
        cb(null, './static/upload')
    },
    filename: function(req, file, cb){
        //returns ext of file, jpg, png, jpep. etc.
        let ext = file.originalname.substr(file.originalname.lastIndexOf('.'))
        cb(null, file.fieldname + '-'+Date.now()+ext)
    }
})
module.exports = store =  multer({storage:storage})
````

Vervolgens heb ik met behulp van een uitleg video een functie geschreven die het plaatje omzetten naar base64 code en dit opslaat naar de database. Ik zet een voorbeeld hiervan hieronder.
````javascript
  const files = req.files;

    if(!files){
        const error = new Error('Please select file')
        error.httpStatusCode = 400
        return next(error)
    }

    // zet het plaatje om naar base64 code
    let imgArray = files.map((file) =>{
        let img = fs.readFileSync(file.path)

        return encode_img = img.toString('base64')
    })

    let result = imgArray.map((src, index) =>{
        //maak een object aan dat opgeslagen kan worden in de mongodb database
        let finalImg= {
            filename:files[index].originalname,
            contenType: files[index].mimetype,
            imageBase64:src
        }

        let newUploadPet = new UploadModelPet(finalImg)
        return newUploadPet
            .save()
            .catch(error =>{
                if(error){
                    if(error,name === 'MongoError' && error.code === 11000) // kijk of het plaatje al bestaat in de database
                    return Promise.reject({error: `Duplicated img`})
                }
                return Promise.reject({ error: error.message || `Cannot upload`}) // error als het plaatje niet al bestaat
            })

    });
    Promise.all(result)
        .then( msg => {
            res.redirect('/pet') // redirecht naar een pagina na het succesvol opslaan van het plaatje
        })
        .catch(err =>{
            res.json(err)
        })
````
Vervolgens heb ik met behulp van de each funtie van handlebars deze data uit de database gehaald en op de pagina verwerkt op de manier die hieronder staat.
```` hbs
<section class="imgGrid">
        {{#each imgAstro}}
            {{#each this}}
                {{#if imageBase64}}
                <section class="uploadImgGrid">
                     <img src='data:{{contentType}};base64,{{imageBase64}}' alt="UploadedImage" class="uploadedImage">
                </section>
                {{/if}}
            {{/each}}
        {{/each}}
    </section>
````


## Front-end
* Uitleg over callback funties.
* Uitleg over promises en fetch.
* Uitleg over Async/Await.



# Week 5


## Project tech
Deze week zijn alle inlever momenten dus was de les gefocust op feedback sessies en eventueel vragen stellen. Ik heb feedback gekregen op mijn wiki aangezien mijn feature af was. 
