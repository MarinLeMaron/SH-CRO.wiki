# Custom Event tracking
Met Squeezely kun je data verzamelen, als je custom data wil verzamelen die de klant invult kun je dit doen met een custom event. Dit lijkt heel erg op de Event tracking van Sitespect, maar er is iets meer code nodig als je variable data wil versturen.

``` Javascript
const DatumSendButton = document.querySelector('.sqzly-form-submit');

DatumSendButton.addEventListener("click", (e) => {
    // Zorg ervoor dat de waarde van het input field wordt opgehaald
    const birthdateInput = document.querySelector('.sqzly-datepicker').value;

    window._sqzl = window._sqzl || [];
    window._sqzl.push({
        "event": "GeboorteDatumEvent",
        "birthdate": birthdateInput // Voeg hier de opgehaalde waarde toe
    });
});
```

In dit voorbeeld plaatsen we een Javascript EventListener op de button in de squeezely personalisatie. Zodra de klant het formulier heeft ingevuld en hij op de button klikt maken we een nieuwe variable aan die de input van de klant uitleest en opslaat. Vervolgens triggeren we een nieuwe event push. In de code zeggen we dat hij een `"event"` moet versturen met de naam `"GeboorteDatumEvent"` vervolgens sturen we ook een variable genaamd `"birthdate"` deze variable vullen we met de variable die we hierboven eerst uitlezen.

Hierdoor versturen we een event met de geboortedatum van de klant naar SQZLY