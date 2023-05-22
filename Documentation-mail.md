# Organisation et contenu des fichiers
## Mail
```
Projet_Admin_II/Woodytoys/dmz/mail/
                                 ├── 📜Dockerfile
                                 └── 📜start.sh
                                 └── 📂dovecot
                                      └─── dovecot.conf
                                 └── 📂postfix
                                      └─── main.cf
                                 └── 📂Client-mail
                                      └─── .muttrc
                                      └─── Dockerfile
                                 └── 📂Client-b2b
                                      └─── .muttrc
                                      └─── Dockerfile
```
## Dockerfile   
![image](https://user-images.githubusercontent.com/115147258/235795012-b1eb5a1e-fac7-4627-bf44-0b6f1dafa79a.png)   

## Démarrage du mail   
* Utiliser la commande `docker-compose up -d`   

## Configuration des services     
* Configuration de Postfix :   
La configuration de Postfix a lieux dans le fichier `main.cf`   
![image](https://user-images.githubusercontent.com/115147258/235797439-e5e67e85-0a8f-4ba3-8a02-dde421d25ec0.png)   
Ce fichier permet de personnaliser le comportement de Postfix pour répondre aux besoins spécifiques d'installation et d'administration.
Le fichier `master.cf` permet quant à lui de limiter/traiter les connexions passant par le port SMTP   
![image](https://user-images.githubusercontent.com/115147258/235798384-a71582f5-3d69-4a13-837a-248532d89c50.png)   
Ce fichier est susceptible d'être modifier avec l'ajout de spamassassin

* Configuration de Dovecot :   
La configuration de Dovecot a lieux dans le fichier `dovecot.conf`      
![image](https://user-images.githubusercontent.com/115147258/235800946-ebb3ebf2-16d2-40b9-a8e9-a9b01d1faad4.png)        
Ce fichier contient les paramètres de configuration de IMAP et POP3 afin que Dovecot les traite correctement.   

* Configuration des Users :   
Cette configuration n'est pas encore fonctionnelle et va changer dans un futur proche.   

* Configuration Mutt :   
Exemple de fichier de configuration du fichier `.muttrc_maxence` provenant de `Woodytoys/pc_users/mutt/.muttrc_maxence`   
![image](https://user-images.githubusercontent.com/115147258/235805786-1b0d7e43-6769-48e8-8b8a-902931fb5534.png)   

## Commandes   
* Afficher le status/lancer/arrêter le service Postfix : `postfix status/start/stop`   
* Lancer/arrêter le service Dovecot : `service dovecot start/stop`   
* Mettre à jour Postfix et Dovecot : `apt-get update && apt-get upgrade Dovecot && apt-get upgrade postfix`   

## Envoi de mail   
* Lancer les conteneurs avec le `docker-compose up -d`   
* Se connecter sur à l'utilisateur pc de votre choix      
* Effectuer la commande `mutt`
* Pour envoyer un mail à un autre user provenant du réseaux Woodytoys écrivez la commande suivante : `mutt -s "Le Sujet de l'email à envoyer" *le destinataire*@woodytoys.be` suivi de `y` pour confirmer l'envoi de l'email.




    

