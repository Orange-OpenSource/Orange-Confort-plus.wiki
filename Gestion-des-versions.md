Nous développons actuellement la v5. 

Lorsque nous publions une version, nous suivons [les bonnes pratiques de versionnement de NPM](https://docs.npmjs.com/cli/v10/commands/npm-version). Voici [un exemple des différentes manœuvres possibles, sur StackOverflow](https://stackoverflow.com/a/63112599).

Pour faire une nouvelle version, il faut donc :

1. s’assurer d’être à jour sur `develop`,
2. _merger_ `develop` sur `main`,
3. puis utiliser `npm version` pour incrémenter la version, avec un mot-clé parmi `patch`, `minor` et `major`. 
    - Si une nouvelle version expérimentale doit être menée, on pourra réutiliser le mécanisme des `prerelease` qui dispose de sous-options supplémentaires (`npm version premajor` par exemple, avec un argument `--preid alpha` pour faire une alpha).
4. pousser la nouvelle version sur GitHub avec `git push && git push --tags`,
5. créer la _release_ sur GitHub depuis [la liste des _tags_](https://github.com/Orange-OpenSource/Orange-Confort-plus/tags), en faisant _"Create release from tag"_ : 
   * pensez à cocher _"Set as a pre-release"_ tant qu’on n’est pas sur une version finale stable ;
   * n’oubliez pas d’y joindre les deux archives `.zip` générées à la racine du projet (et dont le numéro doit correspondre à celui de votre version).
6. Se coordonner avec OMA pour la publier sur les _stores_.
7. Le cas échéant, [mettre à jour le site](https://github.com/Orange-OpenSource/Orange-Confort-plus/wiki/Site-confort%E2%80%90plus).

Et normalement, on est bons !