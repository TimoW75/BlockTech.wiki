# Api

Een API of Application Programming Interface zijn constructies die beschikbaar zij in een programmeer taal en helpen met het een complex systeem makkelijk te maken. 
'
Voor mijn app heb ik gekozen om een Intersection Observer te gebruiken samen met het concept lazy loading. Aangezien ik veel gebruik maak van plaatjes in mijn app heb ik ervoor gekozen om lazy loading te gebruiken. Bij dit principe wordt de content pas ingeladen op het moment dat het ook echt zichtbaar is in de app. Stel dat de gebruiker moet scrollen voordat een plaatje zichtbaar wordt, dan wordt dit plaatje pas geladen op het moment dat de gebruiker er naartoe scrollt. Dit helpt bij de performance van de website en vermindert het data gebruik van de gebruiker. Als de gebruiker een plaatje niet hoeft te zien, dan is deze dus ook niet zichtbaar.


## Intersection Observer in code

Stap 1: 
Het eerste wat gedaan moet worden is een nieuwe variable aangemaakt worden. Deze variable moet een IntersectionObserver toegewezen krijgen. Daarvoor moet wel nog een variable aangemaakt worden met een threshold. Deze threshold geeft aan hoeveel van het plaatje zichbaar moet zijn voordat deze wordt ingeladen. Het nummer 1 betekent dat het hele plaatje zichtbaar moet zijn en 0.1 een klein stukje van het plaatje. De voorbeelde code staat hieronder.
````javascript
let options = {
    threshold: 1
}
const observer = new IntersectionObserver(imageObserver, options);
````

Stap 2:
Bij de html code moet de class lazy worden meegegeven zoald hieronder zichtbaar is.
````hbs
   <section id="aerial" class="notLoaded">
        <input type="checkbox" name="aerial" id="aerialBox">
        <label for="aerial" class="lazy">Aerial Photography</label>
    </section>
````

Stap 3:
Zoals hieronder staat weergegeven moet er vervolgens een variable worden aangemaakt die alle plaatjes selecteert die lazy moeten laden. Daarna moeten we zeggen dat alle plaatjes bekeken moeten worden met behulp van de `observe` method. Als laatst maken we een fuctie aan die iets doet als het plaatje in beeld is. Zo heb ik een classlist toegevoegd aan elk plaatje die de background image weg haald. Op het moment dat de plaatjes in beeld komen wordt deze classlist weggehaald en wordt het echte plaatje ingeladen.

````javascript
function imageObserver(entries, observer){
    entries.forEach(entry => {
        if(entry.isIntersecting){
            const img = entry.target;
            if(img.htmlFor == 'urban'){
                urban.classList.remove("notLoaded")
            }
        } )
    }   
}
let imgs = document.querySelectorAll('label.lazy')

imgs.forEach( img =>{
    observer.observe(img);
})
````