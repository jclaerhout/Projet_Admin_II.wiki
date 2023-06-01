Maxence Demaiffe 2TL2-3

***

# Besoins exprimé dans le cahier des charges   
Le client souhaite 3 sites web différents :
* Outil ERP web

Un logiciel professionnel permettant de gérer un ensemble de processus au sein de l'entreprise afin de gérer plusieurs fonctions de gestion. Ce logiciel doit uniquement être accessible sur le réseau interne de l'entreprise.
* Site web vitrine de leurs produits (https://www.l2-3.ephec-ti.be/)

Site web qui servira pour toutes les personnes qui tentent d'accéder au site de l'entreprise afin de voir les produits qu'ils proposent. Ce site sera fait en HTML/CSS

* Site de vente en ligne B2B (https://b2b.l2-3.ephec-ti.be/) 

Site de vente en ligne qui doit être uniquement accessible aux revendeurs potentiels. Ce site est dynamique et sera fait en PHP/MySQL

***

# Besoin Techniques   
Il faudra mettre en place les éléments techniques suivants :
- Des serveurs web qui contiendront les pages web de nos 3 sites.
- Une base de données
- Location d’un nom de domaine auprès d’un `registar`     

# Choix de logiciel   
## Identification des critères de sélection    
Il est essentiel de disposer d'un serveur web sécurisé qui assure la confidentialité maximale des données de l'entreprise et de ses clients. Cela implique un serveur régulièrement maintenu et utilisant le protocole HTTPS.   
- La préférence est donnée à un serveur open source, car WoodyToys attache de l'importance aux principes du développement durable.   
- Étant donné que l'infrastructure doit être déployée sur des conteneurs, il est impératif que le logiciel soit compatible avec un système Linux.   
- Le serveur web doit être compatible avec PHP et MySQL, car nos sites dynamiques utilisent ces deux technologies.   

* [APACHE Web Server] [[1]](https://httpd.apache.org/)[[2]](https://fr.wikipedia.org/wiki/Apache_HTTP_Server)

• Apache HTTP Server est un projet open-source visant à développer et maintenir un serveur HTTP pour les systèmes d'exploitation modernes tels que UNIX et Windows. L'objectif principal de ce projet est de fournir un serveur sécurisé, performant et évolutif en accord avec les normes HTTP actuelles. Lancé en 1995, le serveur HTTP Apache, également connu sous le nom de "httpd", est devenu le serveur web le plus populaire sur Internet dès avril 1996. En février 2020, il a célébré son 25e anniversaire en tant que projet majeur. [1]

* [NGINX] [[3]](https://www.nginx.com/)[[4]](https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/)

• Nginx - NGINX Open Source, ou tout simplement NGINX (prononcé [ˌɛndʒɪnˈɛks] et également orthographié Nginx ou nginx), est un logiciel libre de serveur Web (HTTP) ainsi qu'un proxy inverse. Il a été créé par Igor Sysoev en 2002 pour répondre aux besoins d'un site russe à très fort trafic appelé Rambler. Sa documentation est disponible dans plusieurs langues. Selon Netcraft, il est le serveur web le plus utilisé au monde depuis avril 2019, tandis que W3techs le classe comme le deuxième serveur le plus utilisé. [2]

* [LIGHTTPD]   

• Lighttpd - lighttpd (prononcé /lighty/) est un serveur web sécurisé, rapide, conforme aux normes et extrêmement flexible, spécialement conçu pour les environnements à haute performance. Contrairement à d'autres serveurs web populaires, lighttpd utilise efficacement la mémoire et les ressources du processeur, ce qui en fait un choix idéal pour tous les types de systèmes, petits ou grands. Grâce à son large éventail de fonctionnalités avancées telles que FastCGI, CGI, Auth, Output-Compression, URL-Rewriting, lighttpd est le serveur web parfait. Il est distribué sous la licence Open Source BSD révisée. [3]

***

# Comparaison des différents choix

Choix | Prix | Documentation | Performance  
--- | ------------- | ----------|-----------
APACHE Web Server | Gratuit(opensource) | Très complète avec de nouvelle mise à jour régulièrement | Stable, 400 connexions possible en simultané, Fiable [[5]](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/)
NGINX | Gratuit(opensource) | Complète avec des mises à jour suffisantes | 1000 connexions en simultané et très fiable en terme d'évolution du trafic  [[5]](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/)

***

# Choix Architecturaux   

***Structure***

* Le serveur WEB se trouvera dans la DMZ  
* La DB se trouvera elle dans la trusted zone 
* La DMZ sera la première zone de notre réseaux depuis internet   
* La zone DMZ contiendra tous les services qui peuvent être accessible par l'extérieur    
* La trusted zone contiendra tous les services qui ne peuvent être accessibles que par l'intérieur

***A mettre en place***

* Positionnement des serveurs web et de la base de données :   
Le serveur web est placé dans la DMZ car elle interagira avec l'extérieur. La DB et le site interne (ERP) quant à eux ont été placée dans la trusted zone afin de mieux protéger les données et de mieux limiter leurs accès.

* Séparation des sites web :   
Le client souhaite avoir un site web accessible en interne (ERP) et deux autres en externe(woodytoys.be et b2b.woodytoys.be), on va donc les séparer en deux.  Le site (woodytoys.be) sera donc placé dans la DMZ car ce n'est qu'une vitrine(statique) et il ne fera pas appel à la base de donnée. Le site dynamique (b2b.woodytoys.be) sera lui aussi dans la DMZ et fera appel à la DB.



***

# Les alternatives d'hébergeurs écologiques ?
L'hébergement web est coute très cher en énergie, entre l'hébergement, le système de refroidissement, les sécurités 24/7... et tout cela à un impact négatif sur l'environnement. Les deux hébergeurs ci dessous sont une bonne alternative pour faire un pas positif pour notre belle planète.

***

# les deux meilleurs hébergeurs verts actuel

1. **[PlanetHoster]** [[6]](https://blog.planethoster.com/les-avantages-dun-hebergement-web-avec-planethoster/)         
Actuellement le meilleur sur le marché français en termes de performance et d'écologie. [[8]](https://www.journaldugeek.com/hebergeur/ecologique/)   

Points positif :    
- Le DataCenter Canadien et le système de refroidissement est alimenté à 100% grâce à un barrage hydraulique et le DataCenter Français ne tourne qu'avec des énergie renouvelables.
- Dans les bureaux, l'entreprise tente également de réduire son impact environnemental.

Points négatif :    
- Ne répond pas à tous les besoins car ne propose que deux variétés d'offres
- N'a pas un prix d'entrée aussi attractif que ses concurrents.

2. **[Infomaniak]** [[7]](https://lesmakers.fr/infomaniak/)            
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

[1] APACHE : https://httpd.apache.org/ consulté le 05/03/2023      
[2] APACHE : https://fr.wikipedia.org/wiki/Apache_HTTP_Server consulté le 17/03/2023      
[3] NGINX : https://www.nginx.com/ consulté le 05/03/2023         
[4] NGINX : https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/ consulté le 05/03/2023         
[5] Comparaisons de performances : https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/ consulté le 17/03/2023           
[6] PlanetHoster : https://blog.planethoster.com/les-avantages-dun-hebergement-web-avec-planethoster/ consulté le 05/03/2023      
[7] Infomaniak : https://lesmakers.fr/infomaniak/ consulté le 05/03/2023      
[8] Comparaison Green Web Hosting : https://www.journaldugeek.com/hebergeur/ecologique/ consulté le 05/03/2023         



