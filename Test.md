Voici le mode opératoire pour tester une version d’Orange Confort+.

1. Trouver la bonne version dans [les _releases_ GitHub](https://github.com/Orange-OpenSource/Orange-Confort-plus/releases).
2. Télécharger l’archive `.zip` correspondante, dans la liste des _assets_ : prenez la version de votre navigateur de prédilection (Firefox ou Chrome / Edge).
3. Pour l’installer, la manipulation diffère légèrement d’un navigateur à l’autre.


### Firefox

1. Ouvrir un nouvel onglet sur [`about:debugging#/runtime/this-firefox`](about:debugging#/runtime/this-firefox),
2. Actionner le bouton « Charger un module complémentaire temporaire » et sélectionnez l’archive `orange-confort-plus-x.x.x-firefox.zip`,
3. Et voilà !

### Chrome / Edge / Chromium

1. Dans Chrome, aller dans « Gérer les extensions »,
2. Actionner « Charger l’extension décompressée »,
3. Choisir le répertoire `dist/extension/` (en vous assurant que le fichier manifeste est celui de Chrome),
4. Et voilà !