**Il y a deux bugs dans le code et c'est votre mission de les trouver ! Voici quelques indices:**

* Le premier est une faute de frappe.
* Le deuxième introduit un conflit éventuel entre deux IDs identiques.

Vous allez chercher ces bugs dans le code, un peu comme dans "Où est Charlie". Une fois les bugs trouvés, corrigez-les ! Ils empêchent le code de marcher correctement (pour l'instant ce n'est même pas possible d'ajouter des tâches à la liste à cause de ces bugs).

Il y a également des améliorations à faire, même s'il ne s'agit pas de bugs proprement dit. Essayez de trouver où vous pouvez optimiser des boucles et vérifiez s'il y a des fonctions qui affichent des informations dans la console de déboggage  qui ne sont pas nécessaires.


***


**Erreur n°1: faute de frappe**, **controller.js ligne 96**

`Controller.prototype.adddItem = function (title) {`

Le nom de la méthode comporte une faute, plus tard quand addItem bien ortographié sera appelé, la console nous indiquera que cette méthode n'existe pas.

Bien ortographié elle doit s'écrire _addItem_ .


***


**Erreur n°2: conflit éventuel entre deux IDs identiques**, **store.js ligne 78**

La méthode anciennement utilisé pour générer un id:

 `var newId = "", charset = "0123456789";`

        for (var i = 0; i < 6; i++) {
     		newId += charset.charAt(Math.floor(Math.random() * charset.length));
		}`

* De un, cette façon de faire utilise 3-4 lignes la ou on pourrait n'en n'utiliser qu'une seule.

* De deux l'ID retourné ne sera pas unique puisqu'il utilise une même série de chiffre dans lequel on pioche aléatoirement.

**On peut utiliser à la place:** `id = new Date().getTime();`

La valeur renvoyée par la méthode getTime() est le nombre de millièmes de secondes entre le 1 janvier 1970 à 00:00:00 UTC et la date indiquée. Ça en fait donc un ID unique.


***

**Erreur n°3: conflit éventuel entre deux IDs identiques**, **store.js ligne 78**

Ancien code:

           `var items;

		self.model.read(function(data) {
			items = data;
		});

		items.forEach(function(item) {
			if (item.id === id) {
				console.log("Element with ID: " + id + " has been removed.");
			}
		});`

On peut voir qu'il y as:

* Une variable item dont sa seule finalité sera d'être utilisé dans la boucle forEach à suivre

* Cette même boucle forEach qui mène à un console.log(), qui n'a rien à faire dans une version finale du code.

Ça rend donc ces lignes de codes inutiles et gourmandes en temps de chargements de l'application.