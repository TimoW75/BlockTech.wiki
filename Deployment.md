# Deployment Services
Een deployment service is een online hosting service. Hiermee krijg je de optie om je app in de cloud te zetten zodat je het kan zien op het web. Ik heb veel gewerkt met een eigen express server en hierbij stonden alle bestanden lokaal. Niks was dus beschikbaar voor andere mensen. Voor deployment heb ik gegeken naar verschillende soorten deploy services. Zo heb ik onderzoek gedaan naar de volgende services:

* https://www.codeinwp.com/blog/best-nodejs-hosting/
* https://geekflare.com/nodejs-hosting-platform/
* https://www.websitebuilderexpert.com/web-hosting/node-js/
* https://azure.microsoft.com/en-us/
* https://www.heroku.com/
* https://vercel.com/dashboard

Ik ben begonnen met mijn app uploaden naar Heroku. Toen mijn app nog niet zo uitgebreid was werkte dit voor mij prima, maar nadat mijn app wat ingewikelder werd kreeg ik op Heroku veel foutmeldingen. Vervolgens heb ik er toen voor gekozen om mijn app naar Vercel te uploaden. Helaas kreeg ik bij vercal ook veel foutmeldingen. Ik ben toen onderzoek gaan doen naar de verschillende redenen en ben toen een video tegengekomen die het probleem bij Heroku voor mij oploste. Ik heb daarom mijn app op Heroku gezet. Heroku was in eerste instantie ook mijn eerste keuze aangezien er weinig configuratie nodig is om het programma in te stellen en omdat Heroku een automatic deploy system heeft waardoor automatisch de nieuwste versie van github wordt gehaald. Mijn app is beschikbaar op deze link: https://blocktech.herokuapp.com/ (De app is gemaakt voor mobiel 414x914. Ik heb hiervoor gekozen omdat dit de viewport is van mijn eigen mobie)

Aangezien ik tegen problemen aanliep op Heroku heb ik al mijn dev-dependencies moeten verwijderen en deze onder de dependencies neer moeten zetten. Ik weet dus wel dat packages zoals     node-sass, nodeman, eslint en dotenv onder de dev-dependencies horen, maar voor een of andere reden werkte de app bij mij niet op Heroku als deze packages onder de dev-dependencies stonden...

# De app deployen

* Log in op Heroku in met github
* Koppel de juiste repository aan Heroku
* Maak een Procfile aan in de root
* Verbind de database door jouw string in te vullen in Heroku


Zet de onderstaande command in de Profile. Deze profile zorgt ervoor dat Heroku de juiste command uitvoert om de server te starten.
```bash
web:node server.js
```