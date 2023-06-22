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

Voor ik begon met het bouwen van de blog-pagina ben ik onderzoek gaan doen naar GraphQL. De opdrachtgever werkte namelijk met GraphQL en geen REST API. Dit kostte mij eventjes tijd om mij hierin te gaan verdiepen. Door te spelen met de aangeleverde playground "[Apollo](https://www.apollographql.com/)" heb ik na een paar uur door het lezen van de aangeleverde docs de data kunnen ophalen. De data die ik heb opgehaald heb ik geschreven met query, dat ziet er als volgt uit:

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
  <img width="500" src="https://github.com/rosahoffer/proof-of-concept/assets/112861375/e630b59f-eea8-4454-97d0-3c2b16f83374">
</details>


