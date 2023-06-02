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
- La préférence est donnée à un serveur open source, car Woodytoys attache de l'importance au développement durable.      
- Le logiciel doit être compatible avec un système Linux.      
- Le serveur web doit être compatible avec PHP et MySQL pour la configuration des sites dynamiques.      

## Identification des différentes possibilités :    

* [APACHE Web Server] [[1]](https://httpd.apache.org/)[[2]](https://fr.wikipedia.org/wiki/Apache_HTTP_Server)

• Apache HTTP Server est un projet open-source visant à développer et maintenir un serveur HTTP pour les systèmes d'exploitation modernes tels que UNIX et Windows. L'objectif principal de ce projet est de fournir un serveur sécurisé, performant et évolutif en accord avec les normes HTTP actuelles. Lancé en 1995, le serveur HTTP Apache, également connu sous le nom de "httpd", est devenu le serveur web le plus populaire sur Internet dès avril 1996. En février 2020, il a célébré son 25e anniversaire en tant que projet majeur. [1]

* [NGINX] [[3]](https://www.nginx.com/)[[4]](https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/)

• Nginx - NGINX Open Source, ou tout simplement NGINX (prononcé [ˌɛndʒɪnˈɛks] et également orthographié Nginx ou nginx), est un logiciel libre de serveur Web (HTTP) ainsi qu'un proxy inverse. Il a été créé par Igor Sysoev en 2002 pour répondre aux besoins d'un site russe à très fort trafic appelé Rambler. Sa documentation est disponible dans plusieurs langues. Selon Netcraft, il est le serveur web le plus utilisé au monde depuis avril 2019, tandis que W3techs le classe comme le deuxième serveur le plus utilisé. [2]

* [LIGHTTPD]   

• Lighttpd - lighttpd (prononcé /lighty/) est un serveur web sécurisé, rapide, conforme aux normes et extrêmement flexible, spécialement conçu pour les environnements à haute performance. Contrairement à d'autres serveurs web populaires, lighttpd utilise efficacement la mémoire et les ressources du processeur, ce qui en fait un choix idéal pour tous les types de systèmes, petits ou grands. Grâce à son large éventail de fonctionnalités avancées telles que FastCGI, CGI, Auth, Output-Compression, URL-Rewriting, lighttpd est le serveur web parfait. Il est distribué sous la licence Open Source BSD révisée. [3]

***

# Comparaison des différents choix

logiciel | https | Virtual hosting | IPv6 | HTTP2 | HTTP3 | PHP 
-------- |---|---|---|---|---|---
APACHE Web Server | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ 
NGINX | ✅ | ✅ | ✅ | ✅ | ✅ | ✅
LIGHTTPD | ✅ | ✅ | ✅ | ✅ | ❌ | ✅

***

# Choix Architecturaux   

***Structure***

Répartir les trois sites sur des serveurs distincts car l'ERP ne doit pas être accessible depuis Internet. Nous ne le placerons donc pas dans la DMZ. Nous placerons les deux sites dynamique dans la DMZ, et l'ERP dans la Trusted-zone, de sorte qu'il ne soit pas accessible depuis l'extérieur.

Par facilité nous ne mettrons pas les deux sites dynamiques sur des serveurs distinct ce qui peux potentiellement poser problème lors d'une pane de serveur ou autre problème éventuel étant donner que les deux sites seront toucher.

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

# Choix et Conclusion :   

Il est difficile de choisir entre Apache et Nginx, mais dans notre projet, nous pouvons opter pour Apache Web Server, car il est mieux adapté pour servir les sites statiques et reste très populaire pour les sites dynamiques. De plus, Apache Web Server offre une consommation de ressources optimisée, ce qui est bénéfique en termes de développement durable.   

***

# Sources :   

[1] APACHE : https://httpd.apache.org/ consulté le 05/03/2023         
[2] APACHE : https://fr.wikipedia.org/wiki/Apache_HTTP_Server consulté le 17/03/2023         
[3] NGINX : https://www.nginx.com/ consulté le 05/03/2023            
[4] NGINX : https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/ consulté le 05/03/2023       
[5] LIGHTTPD : https://www.lighttpd.net/ consulté le 30/05/2023              
[6] Comparaisons de performances : https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/ consulté le 30/03/2023   
[7] Wikipedia, https://fr.wikipedia.org/wiki/Apache_Tomcat consulté le 30/05/2023   
[8] Wikipedia, https://en.wikipedia.org/wiki/Comparison_of_web_server_software, consulté le 30/05/2023              
[9] PlanetHoster : https://blog.planethoster.com/les-avantages-dun-hebergement-web-avec-planethoster/ consulté le 05/03/2023         
[10] Infomaniak : https://lesmakers.fr/infomaniak/ consulté le 05/03/2023         
[11] Comparaison Green Web Hosting : https://www.journaldugeek.com/hebergeur/ecologique/ consulté le 05/03/2023     
[12] Vidéo Youtube Apache vs NGINX de [[IBM technology]](https://www.youtube.com/@IBMTechnology) https://www.youtube.com/@IBMTechnology : https://www.youtube.com/watch?v=9nyiY-psbMs&ab_channel=IBMTechnology consulté le 1/03/2023            



