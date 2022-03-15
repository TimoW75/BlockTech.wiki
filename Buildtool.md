# Buildtools

Als buildtool heb ik ervoor gekozen om SCSS/SASS te gebruiken. Ik heb dit gedaan omdat ik graag meer overzicht wou hebben in mijn css. Met veel pagina's en verschillende soorten styling wordt een css bestand al snel overzichtelijk. Daarom heb ik ervoor gekozen om met scss verschillende bestanden aan te maken voor elke pagina. Ook heb ik 1 bestand waarin alle algemene styling staat zoals variable of grid layout. Vervolgens heb ik 1 bestand waarin deze scss bestanden worden geimporteert en omgezet naar een css bestand. 
Bij het instaleren van sass heb je 2 mogelijkheden voor de layout. Ik heb ervoor gekozen om in scss te schrijven omdat deze manier erg lijkt op de css manier. Bij sass kunnen de `{}`en `;`weggelaten worden, maar ik vond dit minder overzichtelijk en heb daarom voor scss gekozen.

# Werken met scss
Stap 1: Om scss te instaleren gebruiken we de command `npm install sass`

Stap 2: Vervolgens maken we een nieuwe map aan in static genaamd scss. In deze map maken we onze scss bestanden aan. We maken ook 1 bestand aan genaamd app.scss en hierin gaan we alle scss bestanden importeren. Dit doen we met behulp van de import functie en een voorbeeld van de code staat hieronder.
````scss
@import 'algemeen';
@import 'profiel';
@import 'filter';
@import 'form';
````
Stap 3: Het werken met scss is bijna hetzelfde als de standaard css. Wel heb je bij scss de optie voor nesting. Zo kun je dingen bij elkaar toevoegen zoals bij het voorbeeld hieronder. Ik heb hier een class genaamd filtergrid. In deze class staan sections en ik dan deze sections stijlen op de manier hieronder. Omdat de section tag genest staat in de filtergrid class wordt deze section styling alleen toegepast op sections in de filtergrid.
````scss
.filtergrid{
    display: grid;
    grid-template-columns: 1fr 1fr;
    text-align: center;
    section{
        height: 250px;
        border-radius: 30px;
        margin: 10px;
    }
}
````

Stap 4: Om ervoor te zorgen dat de scss wordt omgezet naar css moeten we een script maken in ozne package.json. Ik heb dit script styling genoemd en de code staat hieronder. De laatste statement in dit script geeft de locatie aan waarin de css gezet moet worden. Deze locatie moet je dus ook toevoegen in je handlebars als je de css wil linken.
````json
"styling": "node-sass --watch static/scss/app.scss static/css/app.css",
````

Stap 5: Om vervolgens het script te runnen gebruiken we de command
````bash
npm run styling
````