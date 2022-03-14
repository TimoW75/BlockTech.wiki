# Progressive Enhancement

What will be done server-side, what will be done client-side?

    * Server side: Het selecter van stijlen en het uploaden van foto's
    * Client side: Met behulp van classlist ervoor zorgen dat er tekst in beeld komt die zegt dat er minimaal 1 style geselecteerd moet worden. Een bericht/alert geven als er geen stijl is geselecteerd.

Are you going to use web API's on the client to enhance the user experience?

    * Ik ga een de intersection observer API gebruiken voor lazy loding. Hiermee wil ik de snelheid van mijn app verbeteren door allen de plaatjes te laden die op dat moment bekeken kunnen worden.

What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?

    * Als de javascript uit wordt gezet dan zal de tekst die zegt "selecteer 1 of meer stijlen" in beeld blijven staan. Zie gaat niet weg wanneer een stijl wordt aangeklikt. Ook zal er geen alert komen als de gebruiker geen stijlen heeft geselecteerd en toch op de submit knop niet. De feauture zal niet minder gaan werken als de javasript uit staat.
