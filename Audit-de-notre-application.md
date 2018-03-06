# Performance

Le premier octet est affiché en 0.22sec, début d'affichage en 0.47sec, et affichage complet de la page en 0.55 secondes.

![Performance Todo list](https://user-images.githubusercontent.com/25850815/37034487-bd710ae0-2149-11e8-9188-b9f7941c2558.png)

### 1. Adoptez une politique de cache plus longue dans 10 requêtes

En permettant la conservation des ressources statiques plusieurs jours en cache, on diminue la charge des serveur.

**L'entête expires**

Certaines de nos ressources utilisent l'en-tête HTTP Expires pour disposer d'une politique de cache efficace, ce qui 
correspond à une bonne pratique. Cependant, on devrait envisager d'améliorer sa configuration pour profiter au mieux 
des mécanismes de cache. L'en-tête HTTP Expires se présente sous la forme suivante :

`Expires: Thu, 25 Dec 2014 20:00:00 GMT`

Nous conseillons de paramétrer l'en-tête Expires afin que la date mentionnée soit comprise entre 2 jours et 1 an par 
rapport à aujourd'hui.

### 2. Spécifiez un jeu de caractères
***

# Référencement (SEO)
 
### 1. Il manque une description à cette page
 
La page doit disposer d'une description unique.
Lorsqu'elle est bien configurée, la description de la page se retrouve directement dans les résultats de recherche:

![](https://user-images.githubusercontent.com/25850815/37034961-47a563e0-214b-11e8-94e6-0eccb7fbd2e1.png)

La description de la page est renseignée grâce à la balise `<meta name="description" content="description de la page">`, qui doit être placée dans la balise `<head>`, au début du code.

### 2. Il manque une description à cette page

***

# Sécurité

### 1. Il manque une politique de sécurité sur la provenance des ressources

Il est primordial de restreindre la provenance des contenus d'une page en nous prémunissant d'attaques de type XSS (Cross-Site Scripting).

Une attaque de type XSS (Cross-Site scripting) a pour objectif d'injecter un contenu sur la page.

Pour accroître notre protection contre ces attaques, mettre en place une politique de sécurité qui va expliciter au navigateur web les serveurs qui sont autorisés à délivrer des ressources pour former la page. Si le navigateur effectue une requête vers un serveur non autorisé, il doit en informer l'internaute.

**La solution : configurer un en-tête HTTP "Content-Security-Policy" (CSP)**

Voici un exemple d'utilisation de cet en-tête :

`Content-Security-Policy: script-src 'self' https://apis.google.com`

### 2. 

***

# Design Responsive

Notre application Todo bien gère parfaitement l'affichage sur différentes supports tels que:

Grand écran:

![grand ecran](https://user-images.githubusercontent.com/25850815/36982334-ed3cfb90-208f-11e8-9898-8899693d2288.png)

tablette:

![Format tablette](https://user-images.githubusercontent.com/25850815/36981633-fb16a236-208d-11e8-8949-9e51f749ee8e.png)

smartphone:

![format smartphone](https://user-images.githubusercontent.com/25850815/36981652-02cfff4a-208e-11e8-9bb8-544f587fbcb4.png)