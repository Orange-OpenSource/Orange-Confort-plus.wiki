Quelques précisions pour travailler sur le site [confort-plus.orange.com](https://confort-plus.orange.com).


## Déploiement

Le site est hébergé par GitHub : c’est la branche `gh-pages` qui est déployée. Son contenu correspond (pour le moment) au répertoire `./docs/` sur la branche `main`.


## Servir le site en local sur `gh-pages`

```sh
npx servor . index.html --browse --static 
```


## Redirections

Un certain nombre de fichiers HTML sont sur la branche `gh-pages` et nulle part ailleurs : il s’agit de redirections, d’anciennes URLs qui pointent vers les nouvelles. La mécanique est un peu sale, mais puisque que GitHub Pages ne permet pas de gérer la configuration HTTP, un fichier HTML avec une `<meta http-equiv="">` est requis : 

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>https://confort-plus.orange.com/index.html</title>
    <link rel="canonical" href="https://confort-plus.orange.com/index.html">
    <meta name="robots" content="noindex">
    <meta http-equiv="refresh" content="0; url=https://confort-plus.orange.com/index.html">
</head>
</html>
```

Les répertoires suivants contiennent des redirections **et ne doivent donc pas être supprimés** :

```
crossdom/
  ├── help/
  ├── *.html
demo/
  ├── help/
  ├── *.html
serveur/
  ├── crossdom/
  │   ├── help/
  │   ├── *.html

```

## Fichiers _legacy_

Certains fichiers utilisés par la V4 doivent impérativement rester à la racine : 

```
cookie.html
gifpage.html
testpage.html
help/
```

Si un jour la V4 est décomissionnée, ces fichiers pourraient être supprimés (en assumant le fait que des V4 versions serveurs pourraient atterrir sur des 404).

La page `fonts/size-adjust.html` a servi de référence dans un POC, pas certain de l’intérêt de la conserver.