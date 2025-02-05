## Basic tracking
Dit is de standaard verplichte code die je nodig hebt om event tracking actief te krijgen.

``` Javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event':'clickOnMainCTA'
});
```

## Click tracking
Deze code zorgt ervoor dat je de clicks op een element kan tracken.
``` Javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'button.btn--primary',
    'event':'clickOnMainCTA'
});
```
## Multiple click tracking
Deze code zorgt ervoor dat je de clicks op verschillende elementen kan tracken.
``` Javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'button.btn--primary',
    'event':'clickOnMainCTA'
});
window._stsp.push({
    'selector':'button.btn--secondary',
    'event':'clickOnSecondCTA'
});

```
## Enumerate

Enumarate is handig voor als je meerdere element wil tracken zoals in een list item. Hierdoor geeft Sitespect alle elementen een nummer zodat je ze kan herkennen.

``` Javascript
window._stsp.push({
    'selector':'.header-usps li',
    'event': 'USP-click',
    'enumerate':true,
});
```

## URL mee geven

Je kunt ook de URL van de click meegeven, dit is handig als je op verschillende pagina's een click wil tracken, en daarbij ook de pagina wil weten.

``` Javascript
window._stsp.push({
    'selector':'.header-usps li',
    'event': 'USP-click',
    'enumerate':true,
    'url': document.location.pathname
});
```

## Handige attributes met uitleg
In de tabel hieronder vind je veel gebruikte attributes met hun uitleg

| Command | Description | use |
| --- | --- | --- |
| `'event':'clickOnMainCTA'` | Event naam die je in een metric kan gebruiken | Required |
| `'selector':'.btn--primary,.btn--secondary'` | CSS selector, deze kan je uitbreiden met CSS parents, daarbij kan je meerdere elementen targetten doormiddel van de komma. | Optional |
| `'enumerate': true,` | Geeft het element een nummer, hierdoor kan je met meerdere elmenten weten welke getriggerd werd | Optional |

## Optional attributes
``` Javascript
{
    'event':'clickOnMainCTA'            // Name for the event to be send to STSP                       * Required
    'selector':'button.btn--primary',   // Selector for the event listener                               Optional
    'callback': (data, event) => {}     // Function to be executed after event has been sent             Optional
    'filter': ($node, event) => {}      // Function that is evaluated before event is sent               Optional
    'form': '#newsletterForm'           // when provided, will add a submit listener to a form           Optional
    'track': 'change'                   // when provided, changes the event listener type                Optional
    'delay': 500                        // when provided, will add a delay of .5s before event is sent   Optional
    'enumerate': true,                  // when provided, will add the index of target element to event  Optional
    'match': {                          // when provided, will filter on document.location object        Optional
         pathname: '/en/contact'
    }
}
```

## Check of metric werkt

Zodra je de eventrack en metric heb aangemaakt, voeg je de metric toe aan je experiment. In de preview open je de devtools > Network. Activeer je eventrack door op het geselecteerde element te klikken. Zoek vervolgens in de Network tab je eventtrack op, selecteer deze en bekijk de header output.
Zoek naar `sitespect-info: AC:Y|PV:2|VR:0|MC:2|VC:6|CT:0|M:1|V:0|C:0` Vervolgens kijk je op de `M:1` is, als dit `M:0` is dan komt de eventrack niet bij een metric aan (of je hebt deze niet geactiveerde in het experiment. 

## Custom Value Capture
Soms is een click event niet genoeg, en wil je specifieke data weten. Daarvoor kun je Custom Value Capture gebruiken. In het voorbeeld hieronder capture ik de gebruikte kortingscode en stuur ik die mee met een custom event. Het is belangrijk als een event niet verstuurd wordt om te controleren of de metric in Sitespect goed is ingesteld.

### Capture value instellen
Zorg dat de capture value goed is ingesteld zoals voor het voorbeeld hieronder zou dit de REGEX zijn: GebruikteCode=([^&]+)
We pakken alles na 'GebruikteCode=' tot de '&'. 

Voor het voorbeeld was dit de eventtrack data: /__ssobj/track?event=KortingsCodeError2&GebruikteCode=TEST&x=83475016-1
Dus we pakken alleen 'TEST'

``` Javascript
setTimeout(() => {
    const kortingMeldingSuccess = document.querySelector('.customer-logged-in .message-success.success.message div')?.innerText;
    const kortingSuccessTekst = kortingMeldingSuccess?.includes('korting');

    const kortingMeldingError = document.querySelector('.customer-logged-in .message-error.error.message div')?.innerText;
    const kortingErrorTekst = kortingMeldingError?.includes('korting');

    if (kortingSuccessTekst && kortingMeldingSuccess) {
        window._stsp = window._stsp || [];
        window._stsp.push({
            'event': 'KortingsCodeSuccess',
            'GebruikteCode': function ($node, event) {
                console.log(kortingMeldingSuccess); // Debugging: check of de juiste string wordt gebruikt
                const kortingsCodeMatchSuccess = kortingMeldingSuccess.match(/"([^"]+)"/); // Zoek in de string, niet de boolean!
                    return kortingsCodeMatchSuccess[1];
                }
            })
        } else if (kortingErrorTekst && kortingMeldingError){
            window._stsp = window._stsp || [];
            window._stsp.push({
                'event': 'KortingsCodeError',
                'GebruikteCode': function ($node, event) {
                    console.log(kortingMeldingError); // Debugging: check of de juiste string wordt gebruikt
                    const kortingsCodeMatchError = kortingMeldingError.match(/"([^"]+)"/); // Zoek in de string, niet de boolean!
                        return kortingsCodeMatchError[1];
                    }
                })
        } else {
            return;
        }
}, 2100);

```