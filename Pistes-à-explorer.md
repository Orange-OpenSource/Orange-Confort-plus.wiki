Différentes ressources glanées lors de nos veilles respectives, qui pourraient améliorer le fonctionnement de confort+.

## Tests

- Playwright peut [générer des tests](https://playwright.dev/docs/codegen-intro).

## Architecture

### À questionner

- Embarquer des services tiers : un service pour injecter des scripts tiers ? Un répertoire `vendors` embarqué dans l’extension ?
- Mettre en place un _store_
- Contribution des traductions : éditeur visuel ? Peut-être basé sur xliff ou getText ?

### Mise en place d’un _store_

- Une piste très basique utilisant un `Proxy` natif en JavaScript, par Chris Fernandi, sur [GoMakeThings](https://gomakethings.com/simple-reactive-data-stores-with-vanilla-javascript-and-proxies/).
- [Terii](https://github.com/msanguineti/terii), une version enrichie de [Beedle](https://github.com/Andy-set-studio/beedle) — [POC par Andy Bell pour un article sur CSS-Tricks](https://css-tricks.com/build-a-state-management-system-with-vanilla-javascript/) : sur le même principe à base de Proxy, avec des méthodes se rapprochant de ce qu’on trouve dans les gros _frameworks_.

Un peu en hors-piste, mais qui pourrait servir dans ce contexte : 
- [Implémenter de l’exclusion mutuelle en JavaScript](https://scribe.rip/wait-dont-touch-that-a211832adc3a).

## Réglages

### Lecture à haute voix

* Explorer [SSML](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-synthesis-markup) pour affiner la gestion de la vocalisation.

### Segmentation du texte

Utilisé par plusieurs réglages.

* [`Intl.Segmenter`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter) peut permettre d’affiner la segmentation du texte, pour obtenir les éléments utiles (graphèmes, mots ou phrases).

### Mode lecture

* [deffudle](https://github.com/kepano/defuddle) : une bibliothèque permettant d’isoler le contenu principal d’une page, en remplacement de [Mozilla Readbility](https://github.com/mozilla/readability).