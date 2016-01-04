Les différentes directives utilisées par Chocapix sont définies dans le dossier du composant le plus approprié (par exemple les directives pour les comptes sont dans `app/components/API/account/accounts.js`). Voici leur liste.

## Comptes

* `barsAccount` : définie dans `API/account/accounts.js`.
    * Paramètres :
        * `account` : objet `Account` (compte d'un utilisateur dans un bar)
        * `fullname` : booléen, false (par défaut) pour afficher le pseudo de la personne (si celle-ci en a un), true pour afficher son nom
    * Résultat : affiche le nom de la personne avec un lien vers sa page
    * Exemple :
        * `<bars:account account="compteDeBasile"></bars:account>`
        * `<a title="En savoir plus sur Basile" tooltip="Basile Bruneau" href="#/avironjone/user/4">NTag</a>`
* `barsAccountOneway` : définie dans `API/account/accounts.js`.
    * Identique à `barsAccount` mais avec des bind-once.