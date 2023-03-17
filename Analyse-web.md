Maxence Demaiffe 2TL2-3

***

# Besoins exprimé dans le cahier des charges   
Le client souhaite 3 sites web différents :
* Outil ERP web

Un logiciel professionnel permettant de gérer un ensemble de processus au sein de l'entreprise afin de gérer plusieurs fonctions de gestion. Ce logiciel doit uniquement être accessible sur le réseau interne de l'entreprise.
* Site web vitrine de leurs produits ([www.woodytoys.be](http://www.woodytoys.be/))

Site web qui servira pour toutes les personnes qui tentent d'accéder au site de l'entreprise afin de voir les produits qu'ils proposent. Ce site sera fait en HTML/CSS

* Site de vente en ligne B2B (b2b.woodytoys.be)   

Site de vente en ligne qui doit être uniquement accessible aux revendeurs potentiels. Ce site est dynamique et sera fait en PHP/MySQL

***

# Besoin Techniques   

* Un site de vente en ligne B2B (b2b.woodytoys.be)
* Un site vitrine des différents produits (www.woodytoys.be)
* Serveur HTTP/HTTPS Apache2
* Connexion avec la DB (MySQL)
* Connexion possible avec d'autres conteneurs
* Récupération de données depuis un site
* Changement de port d'écoute en fonction du service (HTTP / HTTPS)   

# Choix de logiciel
 
* [APACHE Web Server](https://httpd.apache.org/)[1]

Le plus populaire et open source serveur web dans le monde. Développé par Apache Software Foundation. Le serveur web Apache peut être installé sur presque tous les systèmes d'opération comme Linux, Unix, Windows, Mac OS X et plus. Presque 60% des serveurs web tournent sous APACHE web serveur.

* [NGINX](https://www.nginx.com/)[2]

Serveur web open source populaire qui inclut également un serveur proxy IMAP/POP3. Il est utilisé par 7.5% des domaines dans le monde. Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource.

***

# Comparaison des différents choix

Choix | Avantages | Inconvénients 
--- | ------------- | ----------
APACHE Web Server | Configuration rapide/Alimente environ 46% des sites web/Un des services web les plus fiables et ancien/Configuration de sécurité assez simple et protection contre DDOS et attaque de force brute intégré au lancement du serveur | Problème lors d'un trafic trop élevé/La sur-configuration peut mener à des failles de sécurités
NGINX | Le plus fiable en therme d'évolutivité et de vitesse/Traite de nombreuses requêtes simultanément(architecture asynchrone et événementielle)/Bonne gestion de l'évolution du trafic | Peu d’hébergeurs offrent la prise en charge de Nginx/Communauté moins développée et donc faible documentation/Une moins bonne option pour servir du contenu dynamique

***

# Choix Architecturaux   

* Le serveur WEB se trouvera dans la DMZ  
* La DB se trouvera elle aussi dans la DMZ 
* La DMZ sera la première zone de notre réseaux depuis internet   
* La zone DMZ contiendra tous les services qui peuvent être accessible par l'extérieur    
* La trusted zone contiendra tous les services qui ne peuvent être accessibles que par    l'intérieur

Nous avons un serveur web se trouvant dans la DMZ et un autre dans l'intranet. Celui dans la DMZ qui est le site vitrine ([www.woodytoys.be](http://www.woodytoys.be/)) sera accessible à tous mais celui dans l'intranet (b2b.woodytoys.be) est seulement destiné au revendeur donc seulement accessible en interne.

***

# Les alternatives d'hébergeurs écologiques ?
L'hébergement web est coute très cher en énergie, entre l'hébergement, le système de refroidissement, les sécurités 24/7... et tout cela à un impact négatif sur l'environnement. Les deux hébergeurs ci dessous sont une bonne alternative pour faire un pas positif pour notre belle planète.

***

# les deux meilleurs hébergeurs verts actuel

1. **PlanetHoster**      
Actuellement le meilleur sur le marché français en termes de performance et d'écologie.

Points positif :    
- Le DataCenter Canadien et le système de refroidissement est alimenté à 100% grâce à un barrage hydraulique et le DataCenter Français ne tourne qu'avec des énergie renouvelables.
- Dans les bureaux, l'entreprise tente également de réduire son impact environnemental.

Points négatif :    
- Ne répond pas à tous les besoins car ne propose que deux variétés d'offres
- N'a pas un prix d'entrée aussi attractif que ses concurrents.

2. **Infomaniak**         
C'est l'un des meilleurs hébergements web suisse qui prend énormément d'engagement vert.

Points positif :   
- Ils utilisent 100% d'énergies renouvelables ( 40% d'énergie verte et 60% d'énergie hydraulique)
- Les dataCenter utilisent l'air extérieur pour le refroidissement
- Compensation à 200% des émissions de CO2

Points négatif :   
- Optimisé World Press et Thème Word Press offert (Ce n'est pas le cas de notre client qui va payer pour des fonctionnalités qu'il n'utilisera pas.
- Nombre de visiteur mensuels limité

***

# Choix de la technologies

* Pourquoi Apache Web Server ?

Nous allons utiliser Apache Web Server pour notre serveur web car en plus d'être le serveur web le plus utilisé dans le monde, c'est un open source. Apache est aussi connu pour sa stabilité et sa fiabilité. En raison de sa grande utilisation, il déploie régulièrement des mises à jours et des correctifs de sécurité mais possède également une grande documentation. Il fonctionne tout aussi bien sur Windows que sur Unix.

Apache a tout de même quelque points négatifs mais ils ne nous impacterons pas vu la taille de notre projet

***

# Sources :   

APACHE [1] : https://httpd.apache.org/
APACHE 2 : https://fr.wikipedia.org/wiki/Apache_HTTP_Server   
NGINX [2] : https://www.nginx.com/   
NGINX 2 : https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/   
Apache Web Server : https://www.sumologic.com/blog/apache-web-server-introduction/      
NGINX VS Apache Web Server : https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/   
Comparatif global : https://detechter.com/the-battle-of-the-web-servers-apache-vs-nginx-vs-lighttpd-2/    
PlanetHoster(1) : https://www.leptidigital.fr/hebergement-web/alternative-planethoster-29355/   
PlanetHoster(2) : https://blog.planethoster.com/les-avantages-dun-hebergement-web-avec-planethoster/   
Infomaniak(1) : https://lesmakers.fr/infomaniak/   
Infomaniak(2) : https://www.infomaniak.com/fr/support/faq/2103/quel-est-le-role-dun-hebergeur-comme-infomaniak
Comparaison Green Web Hosting : https://www.journaldugeek.com/hebergeur/ecologique/      



