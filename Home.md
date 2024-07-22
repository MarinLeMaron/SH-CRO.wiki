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

Event (verplicht): is de naam van het event die je vervolgens in de metric plaatst, zorg dat deze uniek is.
Selector (Optional): De CSS selector voor het element, je kan parents er ook in verwerken. Meerdere selectors zijn mogelijk doormiddel van een komma.


| Command | Description | use |
| --- | --- | --- |
| `'event':'clickOnMainCTA'` | Event naam die je in een metric kan gebruiken | Required |
| `'selector':'button.btn--primary'` | CSS selector, deze kan je uitbreiden met CSS parents, daarbij kan je meerdere elementen targetten doormiddel van de komma. | Optional |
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