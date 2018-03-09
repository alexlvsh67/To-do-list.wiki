# Performance

Le premier octet est affiché en 0.22sec, début d'affichage en 0.47sec, et affichage complet de la page en 0.55 secondes.

![Performance Todo list](https://user-images.githubusercontent.com/25850815/37034487-bd710ae0-2149-11e8-9188-b9f7941c2558.png)

### 1. Adopter une politique de cache plus longue dans 10 requêtes

En permettant la conservation des ressources statiques plusieurs jours en cache, on diminue la charge des serveur.

**L'entête expires**

Certaines de nos ressources utilisent l'en-tête HTTP Expires pour disposer d'une politique de cache efficace, ce qui 
correspond à une bonne pratique. Cependant, on devrait envisager d'améliorer sa configuration pour profiter au mieux 
des mécanismes de cache. L'en-tête HTTP Expires se présente sous la forme suivante :

`Expires: Thu, 25 Dec 2014 20:00:00 GMT`

Nous conseillons de paramétrer l'en-tête Expires afin que la date mentionnée soit comprise entre 2 jours et 1 an par 
rapport à aujourd'hui.

### 2. Spécifier un jeu de caractères

Aucun jeu de caractères n'est spécifié dans l'en-têtes HTTP. La spécification d'un jeu de caractères permet d'accélérer l'affichage des pages dans le navigateur.

Spécifier le jeu de caractères utilisé par la page dans l'en-tête HTTP `Content-Type` permet au navigateur de commencer son analyse tout de suite.

***

# Référencement (SEO)
 
### 1. Il manque une description à cette page
 
La page doit disposer d'une description unique.
Lorsqu'elle est bien configurée, la description de la page se retrouve directement dans les résultats de recherche:

![](https://user-images.githubusercontent.com/25850815/37034961-47a563e0-214b-11e8-94e6-0eccb7fbd2e1.png)

La description de la page est renseignée grâce à la balise `<meta name="description" content="description de la page">`, qui doit être placée dans la balise `<head>`, au début du code.

### 2. Le fichier robots.txt doit être défini

Faciliter au maximum la découverte de notre site par les robots en leur indiquant quelles URLs ne doivent pas être explorées.

**Fichier robots.txt**

Ce fichier est placé à la racine du site et est interprété par les robots en charge du référencement de votre site. Il délivre des instructions pour indiquer les pages à explorer par les robots.



***

# Sécurité

### 1. Il manque une politique de sécurité sur la provenance des ressources

Il est primordial de restreindre la provenance des contenus d'une page en nous prémunissant d'attaques de type XSS (Cross-Site Scripting).

Une attaque de type XSS (Cross-Site scripting) a pour objectif d'injecter un contenu sur la page.

Pour accroître notre protection contre ces attaques, mettre en place une politique de sécurité qui va expliciter au navigateur web les serveurs qui sont autorisés à délivrer des ressources pour former la page. Si le navigateur effectue une requête vers un serveur non autorisé, il doit en informer l'internaute.

**La solution : configurer un en-tête HTTP "Content-Security-Policy" (CSP)**

Voici un exemple d'utilisation de cet en-tête :

`Content-Security-Policy: script-src 'self' https://apis.google.com`

### 2. Bloquer la totalité du contenu lorsqu'une attaque XSS est suspectée

Assurons-nous que le navigateur du client fasse son maximum pour prévenir d'une attaque de type XSS.

Les navigateurs récents disposent de filtres intégrés pour détecter une possible attaque et prévenir l'internaute. Cette fonctionnalité peut cependant être désactivée par le client. Il est conseillé de forcer l'exécution de ces filtres. De plus, dans le cas d'une attaque XSS, il est préférable que l'utilisateur n'ait accès à aucun contenu de la page, afin de prévenir tout risque.

**La solution : configurer un en-tête HTTP "X-XSS-Protection"**

Ajouter l'en-tête HTTP "X-XSS-Protection" avec "1; mode=block" pour valeur (1 pour indiquer l'activation, et mode=block pour préciser que toute la page doit être bloquée en cas de problème).

Exemple: `Header always set X-XSS-Protection "1; mode=block"`

### 3. Cette page est exposée à des attaques du type "clickjacking"

Ne permettons pas à des personnes malveillantes d'intégrer nos pages sur leurs sites.

**Clickjacking**

Ce type d'attaque consiste à intégrer une page sur un site malveillant via des balises <frame> ou <iframe>. Ainsi il est possible de faire croire à un internaute qu'il est sur votre propre page. L'internaute peu averti sera en confiance et sera potentiellement amené à saisir des informations que le site malveillant sera à même d'intercepter.

On donc indiquer quels domaines sont autorisés à intégrer notre page.

**La solution : configurer un en-tête HTTP "X-Frame-Options"**

Trois types de valeurs peuvent être définies :

* DENY pour refuser toute frame ou iframe intégrant la page
* SAMEORIGIN pour n'autoriser que les frames provenant du même nom de domaine
* ALLOW-FROM uri pour préciser les domaines pouvant intégrer la page dans une frame 

Exemple : `Header always set X-FRAME-OPTIONS "DENY"`



***

# Bonne pratique

### 1. Aucune favicon n'est définie

Nous n'avons pas défini de favicon sur cette page. Nous devrions en mettre une en place dans la balise head, comme indiqué ci-dessous :

`<link rel="icon" type="image/png" href="/path/favicon.png" />`

***

# Responsive design

Notre application Todo bien gère parfaitement l'affichage sur différentes supports tels que:

Grand écran:

![grand ecran](https://user-images.githubusercontent.com/25850815/36982334-ed3cfb90-208f-11e8-9898-8899693d2288.png)

tablette:

![Format tablette](https://user-images.githubusercontent.com/25850815/36981633-fb16a236-208d-11e8-8949-9e51f749ee8e.png)

smartphone:

![format smartphone](https://user-images.githubusercontent.com/25850815/36981652-02cfff4a-208e-11e8-9bb8-544f587fbcb4.png)


***

# Conclusion:

### Performance

Notre application Toto-list passe haut la main les test de performances avec son affichage en 1/2 secondes contre 3 secondes pour le site concurrents.

Cependant en s'inspirant des fonctionalités du site concurents, il y as de nombreuses fonctionnalités à rajouter.

Fonctionnalités qui si elles sont bien pensé ne rallongerait que de peu le chargement, mais améliorerait l'expérience utilisateur.

**Voici les fonctionnalités qu'on devrait implémenter à notre application :**

* Créer des catégories de listes ex: Mariage, déménagement ...
* Imprimer la liste directement depuis un bouton.
* Création d'un compte utilisateur avec sauvegarde de la liste en base de donnée.
* Partager la liste sur les réseaux sociaux principaux.
* Amener un bandeau publicitaire pour l'aspect économique du site.
* Créer une application mobile.

### Bonne pratique

Notre application passe également haut la main l'aspect qualité , **la chose à améliorer serait d'intégrer un favicon.** L’intérêt du favicon est ergonomique, esthétique et marketing. C’est un moyen supplémentaire pour un site Internet de véhiculer une image auprès de ses visiteurs. Aujourd’hui, la quasi-totalité des sites Internet professionnels ont un favicon parce qu’on se rend compte que, malgré sa petite taille, il attire néanmoins l’œil et associe un nom de site à une image (plus facilement mémorisable) surtout à l’heure où les navigateurs affichent le mode multi-onglets et qu’il est de plus en plus difficile de s’y retrouver.