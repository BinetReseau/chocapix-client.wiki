Il est nécessaire d'avoir Node et NPM à jour, bower d'installé (`npm install -g bower`) ainsi que grunt (`npm install -g grunt-cli`).

Ensuite pour l'installation :
```
npm install
bower install
```

## Configuration
L'URL du back-end peut être modifiée dans le fichier `app/app.js`, via la variable `APIURL.url`. `OFFURL.url` permet d'indiquer l'URL d'OpenFoodFacts.

## Utilisation
Pour lancer le front et développer, il suffit de faire :
```
grunt serve
```

## Mise en production
Pour compiler les fichiers statiques, il est nécessaire d'avoir gulp d'installé, puis il suffit de faire :
```
gulp build
```