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


## Aliments
Toutes les directives sont définies dans `API/food/food.js`. Elles sont pour la plupart également disponibles en version avec bind-once, en ajoutant `Oneway` à la fin. Exemple : `<bars:sellitem:oneway>`.

* `barsSellitem`
    * Paramètres :
        * `item` : objet `SellItem`
        * `qty` (optionnel) : quantité en unité du `SellItem`
    * Résultat : affiche le nom de l'aliment et un lien vers sa page, plus éventuellement la quantité précisée ainsi que l'unité
    * Exemples :
        * `<bars:sellitem item="sellitemNutella"></bars:sellitem>`
        * `<a title="Voir la fiche de cet aliment" href="#/avironjone/food/14">Nutella</a>`
        * `<bars:sellitem item="sellitemNutella" qty="100"></bars:sellitem>`
        * `100 g de <a title="Voir la fiche de cet aliment" href="#/avironjone/food/14">Nutella</a>`

* `barsSellitemQty`
    * Paramètres :
        * `item` : objet `SellItem`
        * `qty` : quantité en unité du `SellItem`
    * Résultat : affiche la quantité précisée ainsi que l'unité
    * Exemples :
        * `<bars:sellitem:qty item="sellitemNutella" qty="100"></bars:sellitem:qty>`
        * `100 g`
        * `<bars:sellitem:qty item="sellitemCoca" qty="2"></bars:sellitem:qty>`
        * `2 canettes`
        * `<bars:sellitem:qty item="sellitemPizza" qty="4"></bars:sellitem:qty>`
        * `4`

* `barsSellitemPrice`
    * Paramètres :
        * `item` : objet `SellItem`
        * `qty` (optionnel) : quantité en unité du `SellItem`
    * Résultat : affiche le prix correspondant à la quantité précisée, ou le prix unitaire du `SellItem` sinon
    * Exemples :
        * `<bars:sellitem:price item="sellitemNutella" qty="100"></bars:sellitem:price>`
        * `0,38 €`
        * `<bars:sellitem:price item="sellitemNutella"></bars:sellitem:price>`
        * `0,0038 € / g`
        * `<bars:sellitem:price item="sellitemPizza"></bars:sellitem:price>`
        * `2,34 €`