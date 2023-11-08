## Insérer une chaîne

Les chaînes utilisées dans les _templates_ doivent pouvoir être traduites : pour ça, on imite le mécanisme natif des extensions navigateurs avec des dictionnaires au format JSON dans le répertoire `_locales`.

Le service qui gère l’internationalisation est instancié automatiquement. Pour que votre chaîne soit traduite : 

1. Dans le _template_, l’élément HTML qui contiendra la chaîne doit porter un attribut `data-i18n` avec une valeur en _camelCase_ : la clé de la chaine.
2. Dans chaque dictionnaire (deux pour le moment), le fichier JSON correspondant doit contenir une entrée avec la clé en question, et en valeur un objet avec une clé `message`.

### Exemple

```json
"mainButton": {
	"message": "Démarrer Confort+"
},
```

Évidemment, la chaîne en question doit être dans la langue du fichier.

