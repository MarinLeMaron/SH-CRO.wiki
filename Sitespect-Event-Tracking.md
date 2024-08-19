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