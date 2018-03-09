# Donnée technique du site [http://todolistme.net/](http://todolistme.net/)


***

## Performance :

![](https://user-images.githubusercontent.com/25850815/37038577-77e02888-2155-11e8-8024-f04a5c60bb9d.png)

### 1.Priorisé l'affichage du contenu qui intéresse l'utilisateur

   La pub ralentit beaucoup l’affichage du site, il serait préférable de la charger de façon asynchrone ou bien d'intégrer 
   les balise <script> de la pub après le body pour que son affichage ait lieu après la Todo List.

   Ci joint, l’affichage de la pub  qui se charge avant les catégories de liste :

   ![](https://user-images.githubusercontent.com/25850815/36644213-2bdd678e-1a57-11e8-8f2d-ce43e40b10aa.png)

### 2. Autoriser la mise en cache de fichiers consultés

   24 des requêtes ne définissent pas de politique de cache avec Apache

   Les en-têtes Expires sont indispensables pour une politique de cache efficace, et vont grandement impacter le temps de 
   chargement des pages lors des prochaines visites.

   Il faut donc définir une date d'expiration pour chaque ressource : tant que la date n'est pas dépassée, l'utilisateur 
   stocke et utilise la ressource en cache.

### 3. Accélerer le chargement du background

   Le fond d’écran texturé gris met 0,5 secondes à charger, c’est beaucoup trop, il faut donc envisager une compréssion de 
   l’image ou un fond uni.

### 4. Accélerer le chargement de la police

   La police d’écriture  « GoogleFonts » met 0,5 secondes seconde à charger, il y as plusieurs solution à envisager, comme 
   une police de remplacement le temps que la page se charge, ou une police chargé via la feuille de style

### 5. Minimiser le poids du favicon

   La favicon représentant le site dans l’onglet doit être plus légere, elle ne doit idéalement pas dépasser les 10ko, or 
   celle du site fait 17ko. 

### 6. Pourquoi ne pas créer qu'un seul fichier image?

   Créer un sprite CSS pour la dixaine d’image/icones du site ce qui nous permettrait de gagner quelques octets mais 
   surtout autant de requête http inutile au chargement de chaque image.

   Exemple de sprite :    
    
   ![sprite css](https://user-images.githubusercontent.com/25850815/36644400-296e13d8-1a5a-11e8-809d-b99681073207.png)

### 7. Harmoniser les couleurs

   Il à été défini 53 couleurs, et 24 d’entre elles ne sont utilisées qu’une seule fois (certaines peuvent être très 
   proches, exemple : #FF0000 et #FE0000). 
   Je conseille d’harmoniser au maximum les couleurs du site afin de simplifier le CSS mais aussi d’éviter des 
   incohérences dans la charte graphique.

   Toutes ces couleurs ne sont utilisés qu’une seule fois : 

   ![couleur](https://user-images.githubusercontent.com/25850815/36644403-2fa1efe0-1a5a-11e8-801e-c9df80151ae5.png)
    
### 8. Supprimer toutes lignes de code inutile

   Il y as quelques commentaires dans le body, ce sont autant de ligne de code chargé inutilement

### 9. Comprésser, minifier

   Compresser et minifier fichiers Js et Css  permanentait de gagner des octets et donc du temps de chargement.
***


## Bonne pratique :

### 1. Sécuriser le site et l'utilisateur

   Le site n’est pas sécurisé, il contient pourtant un formulaire ou on doit rentrer adresse e-mail et mot de passe, 
   envisager de passer en HTTPS comme sur l'image ci joint :

   ![https](https://user-images.githubusercontent.com/25850815/36644398-255f13e6-1a5a-11e8-9bde-f68ad3eafd6f.png)

### 2. Ajouter les bons attributs

   * La langue de la page n’est pas défini, on devrait rajouter un attribut « lang » ce qui permattrait au liseuse d’écran 
     de prendre correctement en charge le site.

   * Les images ne possèdent pas d’attribut « alt », ce qui pénalise le référencement SEO

### 3. Mettre à jour son code

   La page utilise Jquery 1.9.1 qui est une ancienne version, on devrait envisager de se mettre à niveau  car il y as de 
   nombreux ajouts de correctifs de bugs et de sécurité.

### 4. Eviter les conflits de style

   Il y as plus de 15 fois l’utilisation du mot clé « !important » dans la feuille de style, ç’est trop, il suffirait de 
   modifier quelques regles CSS. 


***

## Responsive design

   Le site n'est pas responsive, il dispose cependant d'une application mobile.

***

## Conclusion :

Apres avoir utilisé plusieurs applications pour tester la performance de ce site, tous s'accorde à dire que la performance générale est plutôt moyenne, cela se traduit par une certaine lenteur d'affichage de la page à l'utilisateur.

Cependant cette application Todo comporte de nombreuses fonctionnalités utiles dont on pourrait s'inspirer.