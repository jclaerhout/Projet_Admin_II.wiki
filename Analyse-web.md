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

# Comparation des différents choix
Choix | Avantages | Inconvénients 
--- | ------------- | ----------
APACHE Web Server | Stable/Fiable/Déploie régulièrement des MAJ/Large communauté et donc large documentation | Problème lors d'un trafic trop élevé/La sur-configuration peut mener à des failles de sécurités
NGINX | Le plus fiable en therme d'évolutivité et de vitesse/Traite de nombreuses requêtes simultanément(architecture asynchrone et événementielle)/Bonne gestion de l'évolution du trafic | Peu d’hébergeurs offrent la prise en charge de Nginx/Communauté moins développée et donc faible documentation/Une moins bonne option pour servir du contenu dynamique
Lighttpd Web Server | Faible consommation de la RAM donc plus efficace/Possède de nombreuses fonctionnalitées | Faible communauté et donc faible documentation/Manque de modules personnalisables et de fonctionnalités avancés/Faible performances pour des sites à plus large trafic



