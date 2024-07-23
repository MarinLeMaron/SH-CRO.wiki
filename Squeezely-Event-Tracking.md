# Custom Event tracking
Als je bepaalde data uit een formulier wil versturen naar SQZLY moet je gebruik maken van een Event push. Dit lijkt heel erg op de Event tracking van Sitespect, maar er is iets meer code nodig als je variable data wil versturen.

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

In dit voorbeeld triggeren