### Analyseren
***

In de analyse fase hebben we in de intro van deze opdracht de leertaak en planning voor de aankomende 3 weken doorgenomen. Hierna heb ik een opdrachtgever gekregen, genaamd: [De Voorhoede](https://www.voorhoede.nl/nl/). Ik ben 's middags naar hun locatie geweest op elkaar te ontmoeten en de opdracht door te spreken. Hiervoor heb ik een debriefing geschreven voor de opdrachtgever om te laten zien dat ik de opdracht heb begrepen.

* [Check hier de debriefing](https://oval-ice-1bd.notion.site/Debriefing-Voorhoede-4f125bf228444bd682c5ce2bdd522928?pvs=4)

Na het schrijven van de debriefing ben ik naar Krijn gegaan om hulp te vragen, omdat ik niet zo goed wist waar ik moest beginnen. Krijn heeft mij hier erg mee geholpen. Zo hebben we stap voor stap gekeken wat ik moet doen en hoe ik dat moet doen. 

### Ontwerpen
***

Tijdens de briefing met Declan en Victor was er al een design ontworpen voor de desktop-versie. Ik mocht dit aanpassen, maar niet de huisstijl veranderen. In eerste opzicht vond ik het ontwerp goed, maar al snel kwam ik er achter dat de filter opties verwarrend waren en niet toepasselijk op een blog pagina. Hiervoor ben ik naar Cyd gegaan om samen te kijken wat betere opties waren en hoe ik dit moest vormgeven. Ook heb ik een mobile-versie ontworpen, omdat deze nog niet gemaakt was. Bekijk [hier](https://www.figma.com/file/3tDuy3e8SrG5Xz4jWiMbLr/De-Voorhoede-%7C-Blog?type=design&node-id=0%3A1&t=lfXwSAytEPnuDwlP-1) het vernieuwde Figma bestand. 

_Ben je benieuwd naar het aangeleverde Figma bestand? Klik dan [hier](https://www.figma.com/file/rSaAfn3gDqHdOC1FeDDMIL/Blogposts-page?type=design&t=lfXwSAytEPnuDwlP-1)!_

![image](https://github.com/rosahoffer/proof-of-concept/assets/112861375/c6b9e875-9ad1-42f8-a0d2-9386a47fe8e0)

### Bouwen
***

Voor ik begon met het bouwen van de blog-pagina ben ik onderzoek gaan doen naar GraphQL. De opdrachtgever werkte namelijk met GraphQL en geen REST API. Dit kostte mij eventjes tijd om mij hierin te gaan verdiepen. Door te spelen met de aangeleverde playground op "[Apollo](https://www.apollographql.com/)" heb ik na een paar uur door het lezen van de aangeleverde docs de data kunnen ophalen. De data die ik heb opgehaald heb ik geschreven met query, dat ziet er als volgt uit:

**De Query - GraphQL**

```js

query BlogPostSearch($pattern: String!, $authorId: [ItemId], $orderBy: [BlogPostModelOrderBy]) {
      allBlogPosts(filter: {
        title: { matches: { pattern: $pattern } },
        authors: { eq: $authorId }
      }, orderBy: $orderBy) {
        title
        slug
        publishDate
        authors {
          id
          name
          image {
            width
            height
            filename
          }
        }
      }
    }
    `
```

Voor de bouwfase ben ik begonnen met HTML en CSS. Hier heb ik binnen no-time een responsive blog-page live gezet. Daarna ben ik gaan kijken wat mij het leukste leek om te maken uit de lijst van de gewenste taken uit de briefing. Dit was de "Autocomplete op title". Zoals altijd kijk ik eerst zelf of het me lukt door onderzoek te doen. Helaas kreeg ik dit niet voor elkaar. Ik ben hulp gaan vragen bij Koop om een stappenplan te maken voor het bouwen van een autocomplete. Dit hebben we samen uitgetekend op het whiteboard.

<details>
<summary><b>Stappenplan Autocomplete<b></summary>
  <img width="800" src="https://github.com/rosahoffer/proof-of-concept/assets/112861375/e630b59f-eea8-4454-97d0-3c2b16f83374">
</details>

Omdat Cyd toevallig tijd voor mij had op de dinsdag en het erg interessant vond toen ze hoorde dat ik een autocomplete moest maken zijn we samen gaan kijken naar een eventuele library voor het maken van een autocomplete. Hier kwamen we niet uit, dus hebben we samen de autocomplete  vanilla JavaScript geschreven. Zelf heb ik de functie geschreven om na 4 karakters met bold op de match te laten tonen. Ook wou de opdrachtgever dat we de API Calls gingen debouncen. Dit heb ik ook zelf toegevoegd. Bekijk hieronder de client-side code:

**De Autocomplete**

```js
// Console.log de array met alle titels
console.log(allTitles);

// Zoek het input-element en het element voor de autocomplete-resultaten op
const input = document.getElementById('search-term');
const autocompleteResults = document.querySelector('.autocomplete-options');

// Functie om de overeenkomende tekst vetgedrukt te maken na 4 karakters
function boldMatch(title, inputValue) {
    const lowerCaseTitle = title.toLowerCase();
    const lowerCaseInputValue = inputValue.toLowerCase();

    // Zoek naar de positie van de overeenkomende tekst
    const matchIndex = lowerCaseTitle.indexOf(lowerCaseInputValue);

    // Controleer of er een overeenkomst is gevonden en deze begint na het vierde karakter
    if (matchIndex !== -1 && matchIndex >= 3) {
        // Maak de overeenkomende tekst vetgedrukt
        const boldMatchText = title.slice(0, matchIndex) + '<b>' + title.slice(matchIndex, matchIndex + inputValue.length) + '</b>' + title.slice(matchIndex + inputValue.length);
        return boldMatchText;
    }

    return title; // Geen overeenkomst na 4 karakters, retourneer de originele titel
}

// Functie voor debouncing
function debounce(func, delay) {
    let timeoutId;
    return function() {
        const context = this;
        const args = arguments;
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(context, args), delay);
    };
}

// Controleer of het input-element bestaat
if (input) {
    // Maak een gedebounceerde versie van de event handler functie
    const debouncedInputHandler = debounce(() => {
        // Leeg de HTML van de autocomplete-resultaten
        autocompleteResults.innerHTML = '';
        // Controleer of de lengte van de ingevoerde waarde groter is dan 0
        if (input.value.length) {
            // Doorloop alle titels
            allTitles.forEach(post => {
                const slug = post.slug;
                if (input.value.length < 4) {
                    // Vergelijk de ingevoerde waarde met de titel zonder hoofdletters
                    const lowerCaseTitle = post.title.toLowerCase();
                    const lowerCaseInputValue = input.value.toLowerCase();
                    const textMatches = lowerCaseTitle.includes(lowerCaseInputValue);
                    if (textMatches) {
                        // Voeg een lijstitem toe aan de autocomplete-resultaten met de link naar de post
                        autocompleteResults.innerHTML += `<li><a href="#${slug}">${post.title}</a></li>`;
                    }
                } else {
                    // Pas de boldMatch-functie toe om de overeenkomende tekst vetgedrukt te maken
                    const result = boldMatch(post.title, input.value);
                    // Voeg een lijstitem toe aan de autocomplete-resultaten met de vetgedrukte overeenkomende tekst
                    autocompleteResults.innerHTML += `<li><a href="#${slug}">${result}</a></li>`;
                }

            });
        }
    }, 300); // Stel de gewenste debounce-vertraging in (bijvoorbeeld 300 milliseconden)

    // Luister naar het 'input' evenement op het input-element met de gedebounceerde functie
    input.addEventListener('input', debouncedInputHandler);
    
}
```

### Integreren
***

Voor het integreren heb ik de blog-pagina gecommit en gepusht naar GitHub. Vervolgens ben ik naar het hosting partij [Cyclic.sh](https://www.cyclic.sh/) gegaan om hier mijn repository te connecten om de blog-pagina live te publiceren. Hierna heb ik de gekregen url geopend in de browser en gecheckt of alles werkt. Daarna heb ik deze url geplakt in mijn repository op GitHub.

### Testen
***

Voor de testfase doe ik verschillende soorten testen. Om bijvoorbeeld te kijken hoe snel mijn blog-pagina laadt, en om ervoor te zorgen dat iedereen mijn pagina kan lezen. Dit doe ik met Lighthouse.

**Performance Test**

Uit te lighthouse-test kwam een score uit van 97. Dit is erg goed. Echter kreeg ik nog wel een paar tips om de score te verbeteren.

* _Eerste reactietijd van server verkorten._
* _Verwijder bronnen die de weergave blokkeren._


<img width="700" src="https://github.com/rosahoffer/proof-of-concept/assets/112861375/f21a1d6d-82f6-4edd-b8d1-a9eeb2054f1e">

**Toegankelijkheid Test**

Uit te lighthouse-test kwam een score uit van 86. Dit kan verbeterd worden. Zo als je kan zien heb ik een aantal  tips gekregen om de score te verbeteren.

* _Knoppen hebben geen toegankelijke naam._
* _Kopelementen worden niet weergegeven in aflopende volgorde._

<img width="700" src="https://github.com/rosahoffer/proof-of-concept/assets/112861375/6aabd2ec-eb5c-4f6e-96b5-206c7b9cdab5">
