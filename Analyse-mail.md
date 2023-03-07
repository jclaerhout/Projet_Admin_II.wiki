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

Il en existe énormément mais nous en avons sélectionné quelques-uns qui nous paraissaient intéressants.

1. **Outlook**  

Microsoft Outlook est un gestionnaire d'informations personnelles et un client de courrier électronique propriétaire édité par Microsoft. Il fait partie de la suite bureautique Microsoft Office. Principalement utilisé en tant qu'application de courrier électronique, il propose aussi un calendrier et un gestionnaire de tâche et de contact.

2. **Mail(Windows)**

Mail est un client de messagerie développé par Microsoft et inclus dans Windows Vista et les versions ultérieures de Windows. La fonction principale de Mail est d'envoyer et de recevoir des e-mails.

3. **Thunderbird**

Mozilla Thunderbird est un client de messagerie, libre, distribué gratuitement par la fondation Mozilla et issu du projet Mozilla. Consacré à l'origine au courrier électronique, aux groupes de discussion, il s'est au fil du temps équipé de fonctionnalités supplémentaires tels qu'agenda, de gestionnaire de tâches et de messagerie instantanée.

4. **Mailbird**

Mailbird est un client de messagerie de bureau pour Windows. Il gère l’envoi et la réception de courriels, les événements, les contacts, partage de fichiers et intégration de vidéoconférences.  

5. **GNOME Evolution**  

Evolution est un logiciel de groupe de travail libre. C'est un client de messagerie et un gestionnaire d'informations personnelles (carnet d'adresses, agenda).

### Comparaison de logiciels serveur mail

De nos jours, les clients mails offrent un peu tous les même fonctionnalités. Tel que l'envoie et la réception de mail, un calendrier, un gestionnaire de taches, un gestionnaire d'évènements...

### Présentation du choix et justification de la solution sélectionnée  

Après quelques réflexion, nous avons choisis d'utiliser Outlook car il est très répandu et donc connu de la plupart des gens. Cela facilitera la prise en main des employés de chez Woodytoys. Il est également très complet en terme de fonctionnalité.  
Outlook organise les courriers électroniques, calendriers, contacts, tâches et listes de tâches. Tout cela, à partir d’un emplacement unique. Cette organisation commence par un compte de courrier. À partir de là, on peut commencer à utiliser des courriers électroniques, à les convertir en tâches ou en rendez-vous et enregistrer des informations sur les personnes avec lesquelles on interagit dans nos contacts, de sorte que l'on n'ait jamais à se souvenir d’une adresse de courrier ou d’un numéro de téléphone.

# 5. Synthèse de la solution finale et de son architecture.  

**Serveur SMTP : Postfix**  

* Permettra le transfère de mail
* Filtrage des messages grace à un logiciel(SpamAssassin)  

**Serveur POP/IMAP : Dovecot**  

* Téléchargement et consultation des messages  
* En harmonie avec Postfix

**Client mail : Outlook**  

* Logiciel très répandu et connu de tous

# Bibliographie
Documentation SMTP : https://fr.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol  
Documentation POP/IMAP : https://support.microsoft.com/fr-fr/office/que-sont-les-protocoles-pop-et-imap-ca2c5799-49f9-4079-aefe-ddca85d5b1c9  
Quel MTA est le meilleur ? https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/  
Documentation Postfix : https://fr.wikipedia.org/wiki/Postfix  
Documentation Exim : https://fr.wikipedia.org/wiki/Exim  
Qu'est ce que Dovecot ? https://stackshare.io/dovecot  
Qu'est ce que Courrier Mail server ? https://stackshare.io/courier-mail-server  
Qu'est ce que Cyrus ? https://doc.ubuntu-fr.org/cyrus  
Explication fonctionnement serveurs mail + solutions architecture et logiciel : https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique   
Différent client mail : https://fr.wikipedia.org/wiki/Client_de_messagerie  
Fontionnalités Outlook : https://support.microsoft.com/fr-fr/office/t%C3%A2ches-de-base-dans-outlook-192eb102-2ee2-4049-b7f5-aa0eb4231fbb#:~:text=Outlook%20organise%20vos%20courriers%20%C3%A9lectroniques,avec%20votre%20compte%20de%20courrier.


