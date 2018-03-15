**Logiciels utilisé:**

* Jasmine 2.9.1


***

Ci joint la page de tests de Jasmine, qui confirme que 30 des tests sont réussi et qu'il n'y as aucun échecs.

![](https://user-images.githubusercontent.com/25850815/37475633-71b96d0a-2873-11e8-9344-71c7414c56e7.png)


***


Les tests complet ici : [ControllerSpec.js](https://github.com/alexlvsh67/To-do-list/blob/master/test/ControllerSpec.js)

Sur ces 30 tests, 9 ont été effectués par mes soins, les voici :

- ligne 61 : Test la vue, doit afficher la todo
- ligne 94 : Test la vue, doit montrer les entrées active
- ligne 106 : Test la vue, doit montrer les entrées complétés
- ligne 162 : Test la vue, doit mettre en évidence le filtre "All" par défaut
- ligne 176 : Test la vue, doit mettre en évidence le filtre "Actif" quand on est sur la page "#/active"
- ligne 191 : Test la mise à jour du modèle, doit mettre a jour toutes les taches à "completed"
- ligne 207 : Test la mise à jour de la vue
- ligne 224 : Test l'ajout d'une nouvelle todo au modèle
- ligne 274 : Test le fait de supprimer une entrée du modèle