Maxence Demaiffe 2TL2-3

***

# Besoins Techniques
Le client souhaite 3 sites web différents :
* Outil ERP web

Un logiciel professionnel permettant de gérer un ensemble de processus au sein de l'entreprise afin de gérer plusieurs fonctions de gestion. Ce progiciel doit uniquement être accessible sur le réseau interne de l'entreprise. (Concerne les services internes)
* Site web vitrine de leurs produits ([www.woodytoys.be](http://www.woodytoys.be/))

Site web qui servira pour toutes les personnes qui tentent d'accéder au site de l'entreprise afin de voir les produits qu'ils proposent. Ce site est uniquement statique et dispose d'un code préexistant en HTML/CSS.

* Site de vente en ligne B2B (b2b.woodytoys.be)
Site de vente en ligne qui doit être uniquement accessible aux revendeurs potentiels. Ce site est dynamique et possède également un code préexistant en PHP/MySQL

***

# Solutions Possibles
 
* APACHE Web Server

Le plus populaire et open source serveur web dans le monde. Développé par Apache Software Foundation. Le serveur web Apache peut être installé sur presque tous les systèmes d'opération comme Linux, Unix, Windows, Mac OS X et plus. Presque 60% des serveurs web tournent sous APACHE web serveur.

* NGINX

Serveur web open source populaire qui inclut également un serveur proxy IMAP/POP3. Il est utilisé par 7.5% des domaines dans le monde. Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource.

* Lighttpd Web Server

Lighttpd Web Server est gratuit et opensource qui est spécifiquement utile pour les applications qui nécessitent une grande rapidité. C'est un serveur très économique en ressources. Utilisé nativement sous Linux/Unix mais peut aussi être installé sous Windows.

***

# Comparaison des différents choix

Choix | Avantages | Inconvénients 
--- | ------------- | ----------
APACHE Web Server | Configuration rapide/Alimente environ 46% des sites web/Un des services web les plus fiables et ancien/Configuration de sécurité assez simple et protection contre DDOS et attaque de force brute intégré au lancement du serveur | Problème lors d'un trafic trop élevé/La sur-configuration peut mener à des failles de sécurités
NGINX | Le plus fiable en therme d'évolutivité et de vitesse/Traite de nombreuses requêtes simultanément(architecture asynchrone et événementielle)/Bonne gestion de l'évolution du trafic | Peu d’hébergeurs offrent la prise en charge de Nginx/Communauté moins développée et donc faible documentation/Une moins bonne option pour servir du contenu dynamique
Lighttpd Web Server | Faible consommation de la RAM donc plus efficace/Possède de nombreuses fonctionnalitées | Faible communauté et donc faible documentation/Manque de modules personnalisables et de fonctionnalités avancés/Faible performances pour des sites à plus large trafic

***

# Qu'est ce que le Green Web Hosting ?
L'hébergement web est très énergievore, entre l'hébergement en lui même, le système de refroidissement, les sécurités 24/7... et tout cela à un impact négatif sur l'environnement. Le Green Web Hosting à pour but de trouver des sources d'énergies renouvelable pour alimenter les data center.

***

# les deux meilleurs hébergeurs verts actuel

1. **PlanetHoster**      
Actuellement le meilleur sur le marché français en therme de performance et d'écologie.

Points positif :    
- Le DataCenter Canadien et le système de refroidissement est alimenté à 100% grâce à un barrage hydraulique et le DataCenter Français ne tourne qu'avec des énergie renouvelables.
- Dans les bureaux, l'entreprise tente également de réduire son impact environnemental.

Points négatif :    
- Ne répond pas à tous les besoins car ne propose que deux variétés d'offres
- N'a pas un prix d'entrée aussi attractif que ses concurrents.

1. **Infomaniak**         
C'est l'un des meilleurs hébergements web suisse qui prend énormément d'engagement vert.

Points positif :   
- Ils utilisent 100% d'énergies renouvelables ( 40% d'énergie verte et 60% d'énergie hydraulique)
- Les dataCenter utilisent l'air extérieur pour le refroidissement
- Compensation à 200% des émissions de CO2
- Certification ISO 50001 sur le Management de l’énergie

Points négatif :   
- Optimisé World Press et Thème Word Press offert (Ce n'est pas le cas de notre client qui va payer pour des fonctionnalités qu'il n'utilisera pas.
- Nombre de visiteur mensuels limité

***

# Choix de la technologies

* Pourquoi Apache Web Server ?

Nous avons décider d'utiliser Apache Web Server pour notre serveur web car en plus d'être le serveur web le plus utilisé dans le monde c'est un open source ce qui réduira grandement le coût du développement. Apache est aussi connu pour sa stabilité et sa fiabilité. En raison de sa grande utilisation, il déploie régulièrement des mises à jours et des correctifs de sécurité mais possède également une grande communauté ce qui facilite l'accès à la documentation. Il fonctionne tout aussi bien sur Windows que sur Unix (nous sommes sous Unix dans notre cas).

Malgré tous ces points positifs Apache a deux désavantages qui auront peu d'impacts sur le projet. Il rencontre quelques soucis lors d'un trafic très élevé sur le site web, mais dans notre cas, le trafic ne sera pas aussi important que pour générer un tel problème. Et enfin, Apache possède tellement d'options de configuration, qu'une sur-configuration pourrait mener à des failles dans la sécurité. Nous tâcherons de limiter nos configuration au nécessaire pour éviter ce problème. Enfin, Apache Web Server dispose d'une configuration pour gérer un serveur reverse-proxy qui devra être placé en frontal du serveur web afin d'optimiser la sécurité sur celui-ci étant donné que des accès depuis l'extérieur seront fréquents sur les sites web de l'entreprise.

***

# Intégration du service

Les deux sites doivent se trouver dans la DMZ pour pouvoir être accessible depuis l'extérieur afin d'être consulté par des clients, et le site ERP doit être placé à l'intérieur de Secured Zone pour qu'elle ne soit accessible que depuis l'intranet.

***

# Sources :   

NGINX : https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/   
Apache Web Server : https://www.sumologic.com/blog/apache-web-server-introduction/   
Lighttpd Web Server : https://www.elegantthemes.com/blog/wordpress/lighttpd-web-server   
NGINX VS Apache Web Server : https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/   
Comparatif global : https://detechter.com/the-battle-of-the-web-servers-apache-vs-nginx-vs-lighttpd-2/   
Statistiques des 3 Web servers : https://w3techs.com/technologies/comparison/ws-apache,ws-lighttpd,ws-nginx   
PlanetHoster(1) : https://www.leptidigital.fr/hebergement-web/alternative-planethoster-29355/   
PlanetHoster(2) : https://blog.planethoster.com/les-avantages-dun-hebergement-web-avec-planethoster/   
Infomaniak(1) : https://lesmakers.fr/infomaniak/   
Infomaniak(2) : https://www.infomaniak.com/fr/support/faq/2103/quel-est-le-role-dun-hebergeur-comme-infomaniak   



