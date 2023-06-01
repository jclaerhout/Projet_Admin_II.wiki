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
Ces lignes de configuration définissent les paramètres pour SMTP dans Postfix. Ce fichier ne contient que comme fonctionnalités la configuration TLS, devrait contenir bien plus comme le filtrage des courriels avec SpamAssassin, les restrictions des destinataires et l'intégration avec Dovecot pour l'authentification des utilisateurs.   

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
* Vérifier si les ports du serveur mail sont bien ouvert : `nmap` / `docker ps`   
## Accès aux logs   
* Depuis le serveur mail : `cat /var/log/postfix.log`   
## Erreurs possible   
* Problème d'accès au ports 25 : Se résolve en indiquant `EXPOSE 25` dans le Dockerfile ou en précisant les ports dans le docker-compose.
* Problème de configuration du service postfix : Vérifier la configuration et l'ortographe cfr ci dessus.



    

