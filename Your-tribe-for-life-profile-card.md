# DLC

## Analyseren
Dit project was voor mij een kans om te beginnen met het leren van SvelteKit en Prismic.io. Voordat ik begon met het ontwerpen en het bouwen ben ik gaan kijken naar de documentatie van Prismic. Ik had met SvelteKit in de vakantie wat gespeeld dus ik voelde me best comfortabel. Nadat ik de documentatie van SvelteKit en Prismic.io gelezen had was dat gevoel weg. 

Ik ben eerst gaan kijken welke data ik in een headless CMS zou willen kunnen bewerken. Omdat heel veel van mijn data wordt ingeladen uit JavaScript ben ik me eerst gaan focussen op de statische data. 

## Ontwerpen
Ik wilde mijn visitekaartje niet te veel aanpassen. Ik ben namelijk heel trots. Ik heb wel de structuur van het visitekaartje aangepast. Ik heb in mijn hoofd wel een data model gemaakt. Dit is belangrijk en het duurde even voordat ik door had welke onderdelen verplicht zijn om te hebben in Prismic.io. 

## Bouwen
Ik heb een tijdje vast gezeten met het verbinden van prismic en sveltekit. Uiteindelijk kwam ik er achter dat de data die in deze regel `const document = await client.getByUID('home', 'homepage')` het zelfde moet zijn als je data in prismic.io en je routes die je in `prismicio.js` hebt staan. Die ziet er bij mij zo uit:
```javascript
import * as prismic from "@prismicio/client";
import config from "../../slicemachine.config.json";

/**
 * The project's Prismic repository name.
 */
export const repositoryName = config.repositoryName;

/**
 * A list of Route Resolver objects that define how a document's `url` field is resolved.
 *
 * {@link https://prismic.io/docs/route-resolver#route-resolver}
 *
 * @type {prismic.ClientConfig["routes"]}
 */
// TODO: Update the routes array to match your project's route structure.
const routes = [
  {
    type: "home",
    uid: "homepage",
    path: "/",
  }
];

/**
 * Creates a Prismic client for the project's repository. The client is used to
 * query content from the Prismic API.
 *
 * @param {prismic.ClientConfig} config - Configuration for the Prismic client.
 */
export const createClient = (config = {}) => {
  const client = prismic.createClient(repositoryName, {
    routes,
    ...config,
  });

  return client;
};
```

Zo kan je bijvoorbeeld het icoontje van de terminal aanpassen vanuit Primic!
```html
<div class="row">
  <div id="applicationIcon" class="terminal-application-icon">
    <img class="terminal-icon" src="{data.icon.url}" alt="Terminal icon">
    <h1>Terminal</h1>
  </div>
</div>
```

In prismic heb ik een element aangemaakt waar je afbeeldingen in kan neerzetten. Die worden dan verstuurd via prismic.io naar `+server.svelte.js` en dan naar `+page.svelte`.

Het is niet veel maar het heeft even geduurd voordat ik het doorhad. Omdat ik het hier begreep betekende het dat ik het op een grote schaal kon toepassen in de squad page.

## Testen
Ik heb heel veel getest met de verbinding tussen prismic.io en SvelteKit. Dit omdat ik niet helemaal doorhad wat de rol van de `uid` was binnen de page die ik gemaakt had in prismic.io. Nu ik dat eenmaal snapte had ik die fout niet meer gemaakt in mijn andere project.

## Integreren
Doormiddel van app.netlify.com kunnen we de sveltekit omgeving hosten met sveltekit geinstalleerd.
