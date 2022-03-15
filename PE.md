# Progressive Enhancement
Wat is Progressive Enhancement?
Progessive enhacements zorgt ervoor dat de gebruikerservaring worden verhoogd. Door gebruikt te maken van client side javascript probeer je de ervaring van de gebruiker te verbeteren. Deze javascript staat los van de app/website en de app/website functioneert ook nog zonder javascript.

What will be done server-side, what will be done client-side?

* Server side: Het selecter van stijlen en het uploaden van foto's
* Client side: Met behulp van classlist ervoor zorgen dat er tekst in beeld komt die zegt dat er minimaal 1 style geselecteerd moet worden. Een bericht/alert geven als er geen stijl is geselecteerd.

Are you going to use web API's on the client to enhance the user experience?

* Ik ga een de intersection observer API gebruiken voor lazy loding. Hiermee wil ik de snelheid van mijn app verbeteren door allen de plaatjes te laden die op dat moment bekeken kunnen worden.

What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?

* Als de javascript uit wordt gezet dan zal de tekst die zegt "selecteer 1 of meer stijlen" in beeld blijven staan. Zie gaat niet weg wanneer een stijl wordt aangeklikt. Ook zal er geen alert komen als de gebruiker geen stijlen heeft geselecteerd en toch op de submit knop niet. De feauture zal niet minder gaan werken als de javasript uit staat.


"Please select 1 or more styles" classlist message voorbeeld:


<img width="50%" alt="textMessage" src="https://github.com/TimoW75/BlockTech/blob/main/static/images/pe.png">


# PE in mijn feature
Ik heb progressive enhancement toegevoegd bij mijn formulier op de style pagina. Op deze pagina is het de bedoeling dat de gebruiker een stijl selecteerd waarin hij/zij foto's maakt. Ik heb bovenaan de pagina een stukje tekst neergezet dat zegt: "Please select one or more styles". Ik heb ervoor gezorgd dat als er 1 of meer dan 1 stijls worden geselecteerd het stukje tekst dan weg gaat. Als de gebruiker geen stijl heeft geselecteerd of de gekoze stijl weer heeft uitgezet dan komt de tekst weer op het beeld te staan. 
Ook heb ik ervoor gezorgd dat als de gebruiker de submit knop indrukt zonder dat er een stijl is geselecteerd er dan een alert in beeld komt. In deze alert staat: "Please select a style".
Als javascritp uitgezet zou worden dan zou mijn feauture dus nog wel werken. Het tekstje bovenaan de pagina zou altijd blijven staan en er zou geen alert komen, maar de feauture werkt nog 100%.
Hieronder is een stukje code zichtbaar van mijn Progressive Enhancement.
<img width="50%" alt="textMessage" src="https://github.com/TimoW75/BlockTech/blob/main/static/images/pe2.png">
