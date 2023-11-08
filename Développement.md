## Insérer une chaîne

Les chaînes utilisées dans les _templates_ doivent pouvoir être traduites : pour ça, on imite le mécanisme natif des extensions navigateurs avec des dictionnaires au format JSON dans le répertoire `_locales`.

Le service qui gère l’internationalisation est instancié automatiquement. Pour que votre chaîne soit traduite : 

1. Dans le _template_, l’élément HTML qui contiendra la chaîne doit porter un attribut `data-i18n` avec une valeur en _camelCase_ : la clé de la chaine.
2. Dans chaque dictionnaire (deux pour le moment), le fichier JSON correspondant doit contenir une entrée avec la clé en question, et en valeur un objet avec une clé `message`.

```json
"mainButton": {
	"message": "Démarrer Confort+"
},
```

Évidemment, la chaîne en question doit être dans la langue du fichier.


## Ajouter un fichier `.ts` dans `app/`

Le cœur de l’application est écrit en TypeScript et compilé en JS. Cela étant dit, les fichiers JavaScript sont ensuite concaténés puis minifiés à l’aide de Terser : vous trouverez un fichier de configuration dans `build/`.

Si votre fichier fait partie de la _toolbar_, il faut donc l’ajouter à la liste de fichiers dans la première entrée `toolbar`.
Si votre fichier est un service, ou simplement propre à l’extension ou au cîoté serveur, il faut l’ajouter à la liste de fichiers correspondante.


## Utiliser une icône Solaris

Les icônes Solaris utilisées sont dans `src/assets/icons` et sont automatiquement compilées dans un _sprite_. Dans l’application, vous pouvez les utiliser facilement grâce au composant `<app-icon>` : 

```html
<app-icon data-name="Lightbulb" data-size="5rem"></app-icon>
```

**Note** : pas besoin d’indiquer le préfixe `ic_`, il est automatiquement utilisé. De plus `data-size` doit avoir une unité — et est pour le moment utilisé dans lmes attributs `width` et `height` (ce qui implique un carré…).