# Git en version control

# Version control
Wat ga ik doen aan version control
* Korte opmerkingen schrijven van wat de push ongeveer inhoud. Zoals: "Update van server.js" of "Database connectie".
* In het nederlands scrhijven zodat de taal hetzelfde blijft
* Code commiten via de terminal zoals in het plaatje hieronder
<img width="100%" alt="Design" src="https://github.com/TimoW75/BlockTech/blob/main/static/images/terminalbash.png">




# .gitignore

De gitignore file is een bestand die je toevoegt in de root van je repository. In een gitignore zet je de bestanden/mappen neer die je niet op github wil hebben. Github leest deze gitignore en slaat dan de mappen/bestanden over. Je gebruikt een gitignore voor bijvoorbeeld de node_modules. De packages kan de gebruiker zelf installeren met de command `npm install` het is dus niet nodig om deze op github te zetten. Ook staat de .env file in de gitignore. In de .env file kan je belangrijke dingen zoals wachtwoorden neerzetten. Deze wil je natuurlijk niet op github hebben staan.

Mijn gitignore:
````bash
node_modules
BlockTech.wiki
.env
````