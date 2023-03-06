Julien Claerhout - 2TL2-3

***

# 1. Fonctionnalités et demandes liée au service 

L'entreprise désire avoir un serveur mail et disposer de trois types d'adresse mail. Chaque email aura un but précis et sera si besoin redirigé vers le bon service.  
Ces adresses mail sont :

* contact@wodytoys.be, redirigé vers le secrétariat.
* b2b@wodytoys.be, redirigé vers les commerciaux.
* nom.prenom@wodytoys.be, une adresse par employé.

Les employés vont pouvoir consulter et envoyer des mails depuis les postes de l'entreprise, en déplacement et à domicile.

# 2. Besoins techniques  

Mise en place d'un service mail :  

* Un serveur SMTP -> pour les échanges de mails.
* Un serveur POP/IMAP -> pour le téléchargement et la consultation de mails.
  
Pour finir, il sera nécessaire d'utiliser un logiciel de filtrage pour vérifier la comformité des mails.(SpamAssassin)


# 3. Choix architecturaux 

### Alternatives possibles  

**Solutions SMTP possible:** Sendmail, Postfix ou Exim(MTA).   

1. **Sendmail**  

Ce MTA est installé par défaut sur la plupart des systèmes Unix mais c'est une solution vieillissante.  
En effet, Sendmail pourrait disparaître dans les prochaines années. Sa part de marché a considérablement chuté depuis 1996, 80% des serveurs de messageries publics l'utilisent à cette époque pour plus que quelque 4% de nos jours.  

|Avantages|Inconvénients|
|-------------------------|-------------------------|
|Configuration impressionnante|Mécanismes de sécurité faibles|
|Très portable|La personnalisation peut être difficile|
|Flexibilité considérable|  

Malheureusement, Sendmail ne peut rivaliser avec Postfix ou Exim dans aucun domaine. Aucune raison évidente ne justifie l'installation de ce MTA.

2. **Postfix**  

Postfix a été créé comme alternative à Sendmail. Il vise à être plus performant en terme de rapidité, de sécurité et facilité d’administration.
Il propose une multitude d'options, de fonctions et de paramètres, avec un design centré sur la sécurité. Il dispose d'un gestionnaire de files d'attente central (contrairement à Exim) et est capable de gérer les files d'attente à un niveau plus élevé et à une vitesse plus impressionnante.

|Avantages|Inconvénients|
|-------------------------|-------------------------|
|Orienté sécurité|Difficile à personnaliser|
|Bonne documentation accessible facilement|
|Compatible avec Sendmail|
|Vitesse de mis en file d'attente élevée|
|Configuration simple|

3. **Exim**  

Exim dispose de fonctionnalités d'intégration exceptionnelles et peut fournir aux administrateurs système ce dont ils ont besoin. Il est capable de prendre en charge la plupart des fonctionnalités MTA et va également avec cPanel, qui est l'un des panneaux de contrôle les plus connus et les plus utilisés disponibles pour les propriétaires de domaine.

|Avantages|Inconvénients|
|-------------------------|-------------------------|
|Compatible avec Sendmail|Peut être compliqué à prendre en main|
|Grande communauté|La vitesse de mise en file d'attente peut être lente|
|Prise en charge de cPanel|L'architecture est monolithique|
|Belle évolutivité|
|Configuration flexible|

Développé pour fonctionner uniquement sur un système d'exploitation Unix.  

**Solution POP/IMAP possible:** Dovecot, Cyrus ou Courrier Mail Server.  

1. **Dovecot**  

Serveur de messagerie IMAP et POP3 open source pour les systèmes UNIX, orienté sécurité. Très bon choix pour les petites et les grandes installations. Il est rapide, simple à installer, ne nécessite aucune administration spéciale et utilise très peu de mémoire.

2. **Cyrus**

Cyrus est un serveur de courriel (MDA) créé dans le but d'optimiser la fiabilité et l'évolutivité, principalement utilisé pour la gestion de très grandes quantités de comptes de courriel.

3. **Courrier mail server**  

Serveur d’agent de transfert de courrier qui fournit des services telles que : ESMTP, IMAP, POP3, SMAP, webmail et liste de diffusion avec des composants individuels. Il est surtout connu pour son composant serveur IMAP.
 
### Justification du choix  

* **Choix SMTP:**  

Nous avons choisis d'utiliser Postfix car il est très répandu et il possède une large documentation. De plus, il a plus d'avantages que d'inconvénients et il est bon dans beaucoup de domaines.  
Sa plus grosse qualité est son orientation sur la sécurité et la fiabilité.  De plus, nous le connaissons déjà partiellement grâce au cours d'Admin I.

* **Choix POP/IMAP:**  

Nous avons choisi d'utiliser Dovecot car il est également très répandu et possède une documentation correcte. Il possède de nombreuses qualités décrites ci-dessus.  
SpamAssassin n'est pas inclut dans la configuration de base mais il est facilement installable.

* **Pour conclure ce point:**

Nous avons fait ces choix principalement parce que l'association de ces deux serveurs permet un service de mail complet répondant aux attentes et aux besoins du client WoodyToys. En effet, pour SMTP, la transmission des mails avec Postfix. Pour POP/IMAP le téléchargement et la consultation en local avec Dovecot.

### Traduction du choix d'architecture en schéma réseau  

![Schéma mail](https://user-images.githubusercontent.com/115146900/223083399-333d5042-5dd1-4ed1-9883-32529e4c5154.png)  

Le service mail doit être accessible depuis l'intérieur de l'entreprise, en déplacement et depuis le domicile des employés(depuis n'importe ou). Il faut donc placer le serveur mail dans la DMZ du réseau.

# 4. Solutions logicielles mail  

### Détermination des critères de choix en regard de la demande du client  

Suite à la demande du client, il nous faut un logiciel de gestion complète des protocoles SMTP et POP/IMAP.

### Identification des solutions possibles  

1. **AlternC**

Ensemble de logiciels libres permettant la gestion d'hébergements mutualisés sous licence GPL v2+. Son avantage est qu'il possède une interface utilisateur très simple à prendre en main tout en possédant des fonctionnalités avancées.

2. **BlueMind**

Suite de logicielle libre de messagerie d’entreprise, d’agendas, carnet de contact, drive, téléphone IP, de travail collaboratif et autres. L’utilisation, l’installation et la gestion dans le temps sont très simples quel que soit votre nombre d’utilisateurs. Possède une documentation accessible et bien rédigée.

3. **OBM**

Solution collaborative sous AGPL v3 qui permet à ses utilisateurs de stocker, organiser et partager des rendez-vous, contacts, courriels, liens, documents et possède des modules complémentaires de type gestion de projet/planning.  
À première vue ce service a l'air vieillissant. Effectivement, sa dernière version date de 2016.  

4. **Posteo**

Fournisseur de messagerie allemand indépendant, pour qui la durabilité, la sécurité, la protection des données et la facilité d'utilisation sont essentiels. Posteo fonctionne entièrement sans publicité et à 100 % avec l'énergie verte fournie par Green Planet Energy. Posteo protège ses utilisateurs grâce à son concept de chiffrement et de sécurité.

5. **Zimbra**

Zimbra est la première plateforme de messagerie libre au monde, alimentant des centaines de millions de boîtes aux lettres dans 140 pays.

### Comparaison de logiciels serveur mail



### Présentation du choix et justification de la solution sélectionnée  

# 5. Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.  

# Sources
Documentation SMTP : https://fr.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol  
Documentation POP/IMAP : https://support.microsoft.com/fr-fr/office/que-sont-les-protocoles-pop-et-imap-ca2c5799-49f9-4079-aefe-ddca85d5b1c9  
Quel MTA est le meilleur ? https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/  
Documentation Postfix : https://fr.wikipedia.org/wiki/Postfix  
Documentation Exim : https://fr.wikipedia.org/wiki/Exim  
Qu'est ce que Dovecot ? https://stackshare.io/dovecot  
Qu'est ce que Courrier Mail server ? https://stackshare.io/courier-mail-server  
Qu'est ce que Cyrus ? https://doc.ubuntu-fr.org/cyrus  
Explication fonctionnement serveurs mail + solutions architecture et logiciel : https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique  
Pourquoi choisir BlueMind ? https://www.bluemind.net/produit/  
Documentation BlueMind : https://forge.bluemind.net/confluence/display/BM4/Documentation+BlueMind  
Site web OBM : https://obm.org/  
Site web Posteo : https://posteo.de/fr  


