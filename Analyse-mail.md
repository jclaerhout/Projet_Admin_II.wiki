Julien Claerhout - 2TL2-3

***

# 1. Identification des fonctionnalités depuis le CdC [1]  

L'entreprise désire avoir un serveur mail et disposer de trois types d'adresse mail. Chaque email aura un but précis et sera si besoin redirigé vers le bon service.  
Ces adresses mail sont :

* contact@wodytoys.be, redirigé vers le secrétariat.
* b2b@wodytoys.be, redirigé vers les commerciaux.
* nom.prenom@wodytoys.be, une adresse par employé.

Les employés vont pouvoir consulter et envoyer des mails depuis les postes de l'entreprise, en déplacement et à domicile.

# 2. Identification des besoins techniques 

Mise en place d'un service mail :  

* Un serveur SMTP -> pour les échanges de mails.
* Un serveur POP/IMAP -> pour le téléchargement et la consultation de mail.
  
Pour finir, il sera nécessaire d'utiliser un logiciel de filtrage pour vérifier la conformité des mails.(SpamAssassin)

# 3. Choix architecturaux  

## Alternatives possibles  

### Gestion des identités utilisateurs [2][15]  

La gestion des utilisateurs est sollicité à deux endroits : 

* Dans l'étape de soumission de l'envoi d'un mail : l'utilisateur doit être authentifié et autorisé. Il faut donc un système qui permettent l'enregistrement des utilisateurs et de leur mode d'authentification.  

* Lors de la récupération des emails. Il est logique que l'utilisateur distant s'authentifie afin que les boîtes email ne soient consultés que par les personnes autorisées.  

Il faut donc définir quel type d'utilisateurs et d'authentification seront utilisés dans le service mail. Pour le mieux, on utilise le système de gestion des utilisateurs global de l'entreprise si elle en dispose (LDAP, Active Directory, Radius…).  
Il existe d'autres options si elle n'en dispose pas :  

* Utilisateurs Unix de l'OS. C'est une option peu sécurisée et peu pratique qui est à réserver uniquement pour des tests.  

* Utilisateurs virtuels. Il s'agit d'utilisateurs qui ne correspondent pas à des comptes Unix (pas de shell ni de home directory) et n'existent que dans le cadre du système de courrier électronique.  Ils peuvent être définis soit dans des fichiers de configuration, soit via une base de données.  

* Fournisseurs d'identité tiers. Tels que Google, Facebook ou GitHub pour gérer les identités des utilisateurs. Ces fournisseurs fournissent des services d'authentification et d'autorisation qui peuvent être intégrés à un service de messagerie via des protocoles tels que OAuth ou SAML. [4]  

En plus du type d'utilisateur, il faut évidemment utiliser un système d'authentification sécurisé, et éviter les solutions trop légères. (Voir analyse de sécurité mail)

### Stockage des boites mails [2][3]  
Pour gérer le stockage des boîtes mail d'un service de messagerie déployé avec des conteneurs Docker, il faut spécifier **`où`** et **`comment`** les emails seront stockés. Afin que les différents agents (surtout le MDA) puissent accéder aux boîtes mail pour y déposer des messages ou les consulter.

**`Où?`**

On a plusieurs options :  

1. **Montage de volume externe** : consiste à stocker les données des boîtes mail en dehors du conteneur. Cela permet de conserver les données même si le conteneur est détruit ou recréé.  

2. **Service de stockage externe** : Tel que Amazon S3, Google Cloud Storage ou un système de fichiers réseau (NFS, Ceph, GlusterFS) pour stocker les données des boîtes mail. Garantit la persistance des données même si les conteneurs sont détruits ou déplacés.

3. **Utilisation d'une base de données** : Dans ce cas, chaque conteneur peut se connecter à la base de données pour accéder aux données des boîtes mail. Cela peut être une solution plus évolutive et flexible. Garantit également la persistance des données même si les conteneurs sont détruits ou déplacés. 

**`Comment?`**

Deux formats sont souvent mentionnés pour les emails : [5]  

* Le format mbox : il s'agit du format de boîte électronique traditionnel Unix, basé sur un fichier unique concaténant les emails les uns après les autres.  Il est peu pratique pour l'accès aux emails, dès lors que la boite mail devient volumineuse. 

* Le format Maildir : ici, les emails sont stockés dans des répertoires, chaque message dans un fichier dédié. Ce format est plus pratique et plus efficace que le format mbox. Dans un cas d'utilisation classique, les formats de mailbox classiques conviennent.  

## Choix posé

### Gestion des identités utilisateurs

Comme l'entreprise ne dispose pas d'un système de gestion des utilisateurs global, nous utilisons pour l'instant des utilisateurs Unix de l'OS car nous sommes encore en phase de test. Le but est de passé à des utilisateurs virtuels car ils sont plus pratique et plus sécurisé que les utilisateurs Unix.

### Stockage des boites mails

Nous sommes partis sur un stockage dans des volumes docker et un format Maildir.  

Des volumes docker car cette solution à beaucoup d'avantages :
* **Persistance des données** :  Si le conteneur est détruit ou recréé, les données restent intactes.  
* **Facilité de sauvegarde et de restauration** : Facile de mettre en place des mécanismes de sauvegarde réguliers et sans avoir besoin d'accéder directement au conteneur. Cela facilite également la restauration des données.  

Maildir plutôt que mbox car : Contrairement à mbox, Maildir ne sauvegarde pas tous les courriels dans le même fichier et ne nécessite donc pas que ce fichier soit bloqué en écriture. Maildir est donc bien plus pratique et performant. [5]  

## Traduction du choix d'architecture en schéma réseau  

![Schéma mail](https://github.com/jclaerhout/Projet_Admin_II/assets/115146900/ff907111-7a4a-4da4-b2fe-c62cb1980166)

Le service mail doit être accessible depuis l'intérieur de l'entreprise, en déplacement et depuis le domicile des employés(depuis n'importe ou). Il faut donc placer le serveur mail dans la DMZ du réseau.  
L'on distingue bien ici le volume pour le stockage des boites mails. On peut aussi avoir un aperçu des technologies choisies mais on en parle plus en details ci-dessous.

# 4. Choix des solutions logicielles  

## Détermination des critères de choix en regard de la demande du client  

Pour respecter la structure du projet, les services de gestion des mails et ceux de consultation seront séparés en deux conteneurs. Le fait qu'un logiciel serveur puisse utiliser les deux protocoles(SMTP et POP/IMAP) ne seront donc pas un critère essentiel.  

### Critères généraux :  
* L'hébergement se fait sur un système de type Linux. Le support sur d'autres OS sera donc un critère plus léger.
* La sécurité, les services doivent supporter TLS.
* La rapidité.
* Les logiciels gratuit seront à privilégier.
* La popularité du logiciel est importante, car plus d'informations sur un logiciel populaire pourront être trouvées.
* Une bonne documentation est toujours un plus.


Il nous faut :  
* Un `MTA` (protocol : SMTP)  
L'entreprise ne fournissant que des mails pour les employés, le serveur n'aura pas besoin d'un logiciel gérant une grande quantité de compte mails.

* Un `MRA` (protocol : POP/IMAP)  
Le support des deux protocoles ce qui permettra aux employés de choisir la manière dont ils veulent consulter leurs mails.

* Un `client mail` lourd (pas de webmail)  

## Identification des solutions possibles [6]  

### Candidats pour le logiciel de serveur SMTP :  
Sur base du cahier des charges, il existe plusieurs logiciels capable de répondre à nos besoins :  

* **Sendmail**   
Ce MTA est installé par défaut sur la plupart des systèmes Unix mais c'est une solution vieillissante. Il est très critiqué pour sa lenteur, sa complexité et sa maintenance compliquée.  

* **Postfix**  
Postfix a été créé comme alternative à Sendmail. Il vise à être plus performant en terme de rapidité, de sécurité et facilité d’administration.
Il propose une multitude d'options, de fonctions et de paramètres, avec un design centré sur la sécurité.  

* **Exim**    
Exim dispose de bonne fonctionnalités d'intégration. Il est capable de prendre en charge la plupart des fonctionnalités MTA. Par contre, il ne met pas les mails en fils d'attentes. Le temps de traitement d'un mail peut être très long.

* **qmail** [7]  
qmail est similaire à Exim ou Postfix, mais possède des commandes simples ce qui le rend efficace. Il a été conçu pour être très sécurisé.

### Candidats pour le logiciel de serveur POP/IMAP :  



## Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés  



## Présentation du choix et justification de la solution sélectionnée  

 

### Alternatives possibles  

**Solutions SMTP possible:** Sendmail, Postfix ou Exim(MTA).   



**Solution POP/IMAP possible:** Dovecot, Cyrus ou Courrier Mail Server.  

1. **Dovecot**  

Serveur de messagerie IMAP et POP3 open source pour les systèmes UNIX, orienté sécurité. Très bon choix pour les petites et les grandes installations. Il est rapide, simple à installer, ne nécessite aucune administration spéciale et utilise très peu de mémoire.

2. **Cyrus**

Cyrus est un serveur de courriel (MDA) créé dans le but d'optimiser la fiabilité et l'évolutivité, principalement utilisé pour la gestion de très grandes quantités de comptes de courriel.

3. **Courrier mail server**  

Serveur d’agent de transfert de courrier qui fournit des services tels que : ESMTP, IMAP, POP3, SMAP, webmail et liste de diffusion avec des composants individuels. Il est surtout connu pour son composant serveur IMAP.

**INSERER AVANTAGES ET INCONVENIENTS**

### Justification du choix  

* **Choix SMTP:**  

Nous avons choisi d'utiliser Postfix car il est très répandu et il possède une large documentation. De plus, il a plus d'avantages que d'inconvénients et il est bon dans beaucoup de domaines.  
Sa plus grosse qualité est son orientation sur la sécurité et la fiabilité.  De plus, nous le connaissons déjà partiellement grâce au cours d'Admin I.

* **Choix POP/IMAP:**  

Nous avons choisi d'utiliser Dovecot car il est également très répandu et possède une documentation correcte. Il possède de nombreuses qualités décrites ci-dessus.  
SpamAssassin n'est pas inclus dans la configuration de base mais il est facilement installable.

* **Pour conclure ce point:**

Nous avons fait ces choix principalement parce que l'association de ces deux serveurs permet un service de mail complet répondant aux attentes et aux besoins du client WoodyToys. En effet, pour SMTP, la transmission des mails avec Postfix. Pour POP/IMAP le téléchargement et la consultation en local avec Dovecot.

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

De nos jours, les clients mails offrent un peu tous les mêmes fonctionnalités. Tel que l'envoie et la réception de mail, un calendrier, un gestionnaire de tâches, un gestionnaire d'évènements...

### Présentation du choix et justification de la solution sélectionnée  

Après quelques réflexions, nous avons choisi d'utiliser Outlook car il est très répandu et donc connu de la plupart des gens. Cela facilitera la prise en main des employés de chez Woodytoys. Il est également très complet en terme de fonctionnalité.  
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
[1] Cahier des charge du projet, https://ephec-my.sharepoint.com/:b:/g/personal/he202145_students_ephec_be/EYU9JipqaPBOsgJr_ZaB4IYBSS0njyw78wlJNArZRe5KaA?e=gljHwh, consulté le 30/05/2023  
[2] Point 6 de la synthèse du cours d'Admin système II de l'Ephec par Mme. V.Van Den Schriek, https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=77107, consulté le 30/05/2023  
[3] Prompt chatGPT : '
Comment gérer le stockage des boites mail d'un service mail déployé avec des container docker?', consulté le 30/05/2023  
[4] Prompt chatGPT : 'Gestion des identités utilisateurs d'un service mail', consulté le 30/05/2023  
[5] Article Wikipedia Maildir, https://fr.wikipedia.org/wiki/Maildir#:~:text=6.2%20Liens%20externes-,Principe,logiciel%20de%20client%20de%20messagerie., consulté le 30/05/23  
[6] Quel MTA est le meilleur?, https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/, consulté le 06/03/2023  
[7] Article Wikipedia qmail, https://fr.wikipedia.org/wiki/Qmail, consulté le 06/03/2023  


[2] Article Wikipedia SMTP, https://fr.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol, consulté le 30/05/2023  
[3] Article POP/IMAP : https://support.microsoft.com/fr-fr/office/que-sont-les-protocoles-pop-et-imap-ca2c5799-49f9-4079-aefe-ddca85d5b1c9, consulté le 06/03/2023    
[!5] Article Wikipedia Postfix, https://fr.wikipedia.org/wiki/Postfix, consulté le 06/03/2023  
[!6] Article Wikipedia Exim, https://fr.wikipedia.org/wiki/Exim, consulté le 06/03/2023  
[!7] Qu'est ce que Dovecot ? https://stackshare.io/dovecot, consulté le 06/03/2023  
[!8] Qu'est ce que Courrier Mail server ? https://stackshare.io/courier-mail-server, consulté le 06/03/2023  
[!9] Qu'est ce que Cyrus ? https://doc.ubuntu-fr.org/cyrus, consulté le 06/03/2023  
[!10] Article wikipedia fonctionnement serveurs mail + solutions architecture et logiciel, https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique, consulté le 06/03/2023   
[!11] Article wikipedia client mail, https://fr.wikipedia.org/wiki/Client_de_messagerie, consulté le 06/03/2023  
[!12] Fontionnalités Outlook, https://support.microsoft.com/fr-fr/office/t%C3%A2ches-de-base-dans-outlook-192eb102-2ee2-4049-b7f5-aa0eb4231fbb#:~:text=Outlook%20organise%20vos%20courriers%20%C3%A9lectroniques,avec%20votre%20compte%20de%20courrier, consulté le 06/03/2023    


