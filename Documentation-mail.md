# Organisation et contenu des fichiers
## Mail
```
Projet_Admin_II/Woodytoys/dmz/mail/
                                 ├── 📜Dockerfile
                                 └── 📂ssl
                                      └─── init_ssl.sh
                                 └── 📂opendkim
                                      └─── dkim_key.txt
                                 └── 📂dovecot
                                      └─── dovecot.conf
                                 └── 📂postfix
                                      └─── main.cf
                                      └─── master.cf
                                 └── 📂Client-mail
                                      └─── .muttrc
                                      └─── Dockerfile
                                 └── 📂Client-b2b
                                      └─── .muttrc
                                      └─── Dockerfile
```
## Dockerfile   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/1480b2d4-3861-4e8f-87f6-fb6930240b76)      

## Démarrage du mail   
* Utiliser la commande `docker-compose up -d`   

# Configuration des services     
* Configuration de Postfix :   
La configuration de Postfix a lieux dans le fichier `main.cf` :      
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/85c41d80-b67f-4bd3-a717-778695c7b676)   
Ce fichier permet de personnaliser le comportement de Postfix pour répondre aux besoins spécifiques d'installation et d'administration.   
- Le bout de code ou sont défini tout les paramètres de configuration avec smtp et smtpd servent à définir le chemin des certificats ssl `smtpd_tls_cert_file=/etc/ssl/certs/server.crt` et `smtpd_tls_key_file=/etc/ssl/private/server.key`, on définit aussi l'utilisation de tls/ssl "obligatoire". Cette commande est à modifier/adapter pour correspondre a votre configuration.   
- Les lignes dans le Dockerfile concernant DKIM installent et configurent OpenDKIM dans le conteneur Docker, créent un répertoire pour les fichiers de configuration, et fournissent les clés DKIM nécessaires pour la signature et la vérification des emails sortants du domaine "l2-3.ephec-ti.be".      

Fichier `master.cf` :   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/466487b2-8a38-438c-8be1-27b39b3314e7)   
Ces lignes de configuration définissent les paramètres pour SMTP dans Postfix. Ce fichier ne contient que comme fonctionnalités la configuration TLS, devrait pourrait contenir plus comme le filtrage des courriels avec SpamAssassin ou d'autres fonctionnalités.   

* Configuration de Dovecot :   
La configuration de Dovecot a lieux dans le fichier `dovecot.conf`      
![image](https://user-images.githubusercontent.com/115147258/235800946-ebb3ebf2-16d2-40b9-a8e9-a9b01d1faad4.png)        
Ce fichier contient les paramètres de configuration de IMAP et POP3 afin que Dovecot les traite correctement.   

# Configuration des Users :   
Les users `contact` et `b2b` sont configuré grace à deux fichiers.   

- Fichier .muttrc :   
Exemple de fichier .muttrc pour l'utilisateur `contact` provenant de `Client-mail`   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/18e86218-86f7-43ee-a80f-507dc5ffcc87)   
- Fichier Dockerfile :   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/e7fd3091-e43a-4f6e-90a2-269d6594031b)   
Ces fichiers permette la configuration des utilisateurs et leurs permet d'utiliser mutt, un client de messagerie libre en mode console. Ce qui donne une facilité dans la rédaction et l'envoi de mails.    

# Configuration des mesures de sécurités :    
DKIM :   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/e3d38db4-608f-402d-8047-92dfb071d96d)      
## Explication de ces lignes provenant du Dockerfile :     
- La ligne "RUN apt-get update && apt-get install -y opendkim opendkim-tools" garantit que les outils OpenDKIM nécessaires sont installés dans le conteneur Docker.

- La ligne "RUN mkdir /etc/opendkim" crée un répertoire nommé "/etc/opendkim" dans le système de fichiers du conteneur Docker. Ce répertoire sera utilisé pour stocker les fichiers de configuration d'OpenDKIM.

- La ligne "COPY opendkim/dkim_key.txt /etc/opendkim/" copie le contenu du fichier "dkim_key.txt" dans le répertoire "/etc/opendkim" du conteneur Docker. Le fichier "dkim_key.txt" contient la clé publique DKIM, qui sera utilisée pour la vérification des signatures DKIM des emails sortants.

## Configuration dkim dans le fichier zone :   
```
dkimkey._domainkey.l2-3.ephec-ti.be.      IN     TXT    "v=DKIM1;t=s;p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQD+v15Jb5SH4UHOXtHL5brt0qBKL9WPvsNjxNgPK+0mibN07P0FYeqrAUfJjLM8bgWlBIAdkmBUtMZe4Z73qraxEROiZLYo3PHmMhAoWL1UfrV7YXQ84Isic4PggIL70JhrUSHpORq3IL5ohhlLALFJwNbns5Cjajx7RA450iZn1QIDAQAB";

_domainkey.l2-3.ephec-ti.be.            IN     TXT    "o=~;";

_83C41C9EA56BC983BE51B08F4132A15D.l2-3.ephec-ti.be. 3600 IN CNAME 128441F103B8A3FF86399E4AF026D25A.F23D00869FBAEAE093434D9FC43A32DC.868fd468d7a6cab.comodoca.com.;
```

Les lignes suivantes correspondent aux enregistrements DNS liés à DKIM pour le domaine "l2-3.ephec-ti.be":

- L'enregistrement `dkimkey._domainkey.l2-3.ephec-ti.be. IN TXT` spécifie la clé publique DKIM pour le domaine. La clé est utilisée pour la vérification des signatures DKIM des emails sortants. Cette clé est définie avec les paramètres `v=DKIM1` (version DKIM), `t=s` (type de clé DKIM : `s` pour une clé générée par l'émetteur) et est suivit de la clé publique DKIM.

- L'enregistrement `_domainkey.l2-3.ephec-ti.be. IN TXT" spécifie les options de configuration DKIM pour le domaine. Dans ce cas, l'option "o=~;` est définie, ce qui indique que les politiques d'authentification DKIM sont flexibles et permettent différents résultats de vérification.

- L'enregistrement `_83C41C9EA56BC983BE51B08F4132A15D.l2-3.ephec-ti.be. 3600 IN CNAME 128441F103B8A3FF86399E4AF026D25A.F23D00869FBAEAE093434D9FC43A32DC.868fd468d7a6cab.comodoca.com.` Cet enregistrement CNAME permet de faire le lien entre le sous-domaine `_83C41C9EA56BC983BE51B08F4132A15D.l2-3.ephec-ti.be.` et le domaine `comodoca.com` pour les requêtes DKIM, permettant ainsi la gestion des clés DKIM par le domaine spécifié, dans ce cas `comodoca.com`

# Commandes   
* Afficher le status/lancer/arrêter le service Postfix : `postfix status/start/stop`   
* Lancer/arrêter le service Dovecot : `service dovecot start/stop`   
* Mettre à jour Postfix et Dovecot : `apt-get update && apt-get upgrade Dovecot && apt-get upgrade postfix`   

# Envoi de mail   
* Lancer les conteneurs avec le `docker-compose up -d`   
* Se connecter sur à l'utilisateur pc de votre choix      
* Effectuer la commande `mutt`
* Pour envoyer un mail à un autre user provenant du réseaux Woodytoys écrivez la commande suivante : `mutt -s "Le Sujet de l'email à envoyer" *le destinataire*` suivi de `y` pour confirmer l'envoi de l'email.   

# Troubleshooting   
## Commandes   
* Vérifier que le service postfix est en cours d'utilisation : `postfix status`
* Vérifier que le service dovecot est en cours d'utilisation : `service dovecot start`      
* Vérifier si les ports du serveur mail sont bien exposés : `nmap -nltpu` / `docker container ls`
* Vérifier si les ports sont bien accessible depuis l'extérieur `à partir de votre machine : `nmap -Pn "IP de votre réseau"`    
## Accès aux logs   
* Depuis le serveur mail pour postfix : `cat /var/log/postfix.log`   
* Depuis le serveur mail pour dovecot : `cat /var/log/dovecot.log`      
## Erreurs possible   
* Problème d'accès au ports : Se résolve en indiquant `EXPOSE *port*` dans le Dockerfile et/ou en précisant les ports dans le docker-compose.
* Problème de configuration du service postfix : Vérifier la configuration et l'ortographe cfr ci dessus.



    

