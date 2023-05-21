
# Organisation et contenu des fichiers
## Web Externe (www et b2b)
```
Projet_Admin_II/Woodytoys/dmz/web-externe/
                                         ├── 📜Dockerfile
                                         ├── 📂config
                                         |    ├── 📂sites
                                         |    |     ├── 📜b2b.conf
                                         |    |     └── 📜vitrine.conf
                                         |    ├── 📜apache2.conf
                                         |    └── 📜ports.conf
                                         └── 📂sites
                                              ├── 📂html
                                              |    └── 📜index.html
                                              └── 📂php
                                                   └── 📜index.php
```
### Dockerfile
Dans le Dockerfile du serveur web on récupère l'image php:8.0-apache on installe mysqli. 
On créé deux dossiers pour les logs.
Ensuite on copie les fichiers configs dans les zone apache
Et enfin on run les fichiers config pour enable les virtual hosts

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/93406828/d446ee8b-3727-4e46-af79-298911418c4a)

### Configs
#### Sites
On a deux virtual hosts, ils sont similaires et possèdent juste un directory différent et un server name et alias différent.  

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/93406828/c62bc816-4d2d-4265-8ca6-e4d2c484f378)


### Sites
#### html  
une page html toute simple avec simplement un message "Bienvenue sur le site Woodytoys Vitrine"

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/93406828/cf5e2109-4032-4ae5-8e47-c7ef0e1c28db)

#### php  
Dans le fichier index.php on a la page web avec du php. On se connecte à la base de données et on fait un ``SELECT * FROM Produits;`` et on affiche les informations reçues dans un tableau HTML.

![photo_2023-05-02_23-33-33](https://user-images.githubusercontent.com/93406828/235791140-7f4de9f5-0349-4583-9aa4-4f833e6b2fa5.jpg)




### docker-compose
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/93406828/84752a4d-1ace-4872-89d6-f7712c238208)

## Web Interne
```
Projet_Admin_II/Woodytoys/trusted-zone/web-interne/
                                 ├── 📜Dockerfile
                                 └── 📂php
                                      └── 📂src
                                           └── 📜index.php
```
### Dockerfile
Dans le Dockerfile du serveur web on récupère l'image php:8.0-apache et installe mysqli

![image](https://user-images.githubusercontent.com/93406828/232753659-fd34f5f9-8a27-4afa-913b-750d69b81483.png)

### index.php
Dans le fichier index.php on a la page web avec du php. On se connecte à la base de données et on fait un ``SELECT * FROM Produits;`` et on affiche les informations reçues dans un tableau HTML

![photo_2023-05-02_23-33-33](https://user-images.githubusercontent.com/93406828/235791140-7f4de9f5-0349-4583-9aa4-4f833e6b2fa5.jpg)

### Dockerfile

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/93406828/239da306-95df-4cb5-917b-088b59a0c2a8)


## Base de données
```
Projet_Admin_II/Woodytoys/database-zone/db/
                                         ├── 📜Dockerfile
                                         └── 📜data.sql
```

### data.sql
Le fichier data.sql pour l'instant est très simpliste. Créé une database avec une table et ajoute des éléments d'exemple dedans.  

![image](https://user-images.githubusercontent.com/93406828/232753339-50b87e00-ded7-43a0-ba8d-3bcfffe62e7b.png)

### Dockerfile
Le Dockerfile de la base de données ne fait que récupérer l'image mysql  

![image](https://user-images.githubusercontent.com/93406828/232755129-c6fd3800-e6be-4590-9784-afd373b849ae.png)


### docker-compose  
![image](https://user-images.githubusercontent.com/93406828/232771767-77c9e543-865a-4cab-8a90-c354d5adc5c5.png)

# Utilisateur actuels de la base de données
Pour l'instant dans notre base de données afin de pouvoir effectuer nos tests il n'y a qu'un utilisateur root.

![photo_2023-05-02_23-43-43](https://user-images.githubusercontent.com/93406828/235792681-1aeceb05-da8e-4cf3-9d4d-30f4ab365cd4.jpg)

# Commandes utiles

## Tester le fonctionnement du serveur web: 
* `lynx [ip/url du serveur web]`
* `telnet [ip/url du serveur web]`

## Se connecter à la base de données mysql:
* Rentrer dans le container de la base de données:
`docker exec -ti database bin/bash`

* Se connecter à la base de données mysql:
`mysql -u [nom de l'utilisateur] -p[mot de passe]`

## Ajout d'un utilisateur à la Base de données
* Exemple d'ajout d'utilisateur à la base de données VOIR [CREATE USER documentation](https://dev.mysql.com/doc/refman/8.0/en/create-user.html)  
Exemple d'utilisation: `CREATE USER [nom de l'utilisateur] IDENTIFIED BY '[mot de passe]';`

## Donner des droits à un utilisateur de la Base de données
* Pour donner des droits à un utilisateur voir [GRANT documentation](https://dev.mysql.com/doc/refman/8.0/en/grant.html)   
Exemple d'utilisation: `GRANt [rôle] ON [base de données/table] TO [nom de l'utilisateur];`

## Modifier les droits d'un utilisateur de la Base de données
* Pour modifier les droits d'un utilisateur mysql voir [ALTER USER documentation](https://dev.mysql.com/doc/refman/8.0/en/alter-user.html)  
Exemple d'utilisation: 'ALTER USER [nom de l'utilisateur] SET [option] [nouvelle valeur];`

## Supprimer un utilisateur de la Base de données
* Pour supprimer un utilisateur de la base de données voir [DROP USER documentation](https://dev.mysql.com/doc/refman/8.0/en/drop-user.html)  
Exemple d'utilisation: `DROP USER [nom de l'utilisateur à supprimer];`



# Troubleshooting

## Commandes 
* Vérifier la connexion entre le serveur web et la base de données à l'aide de la commande : `ping [service IP]` [man page ping](https://linux.die.net/man/8/ping)
* Vérifier si les ports sont bien ouvert : `nmap` -> utilisation : `nmap localhost` [man page nmap](https://linux.die.net/man/1/nmap)
* Regarder si les services tournent `sudo service --status-all`  

## Logs
* `docker logs [nom du container]`

# Erreurs fréquentes

* Oubli de l'ouverture des ports UDP et TCP du port 80 pour le container du serveurs Web.
=> le service n'est pas joignable car le port est fermé (ou déjà utilisé par un autre service) et donc inaccessible. Pour ouvrir les ports il faut les définir dans le docker-compose à l'aide de la directive: ports: - "80:80/tcp" - "80:80/udp" ou bien dans le dockerfile avec : expose 80/udp et expose 80/tcp

* Oubli de l'ouverture des ports TCP du port 3306 pour le container de la base de données.
=> le service n'est pas joignable car le port est fermé (ou déjà utilisé par un autre service) et donc inaccessible. Pour ouvrir les ports il faut les définir dans le docker-compose à l'aide de la directive: ports: - "3306:3306/tcp" ou bien dans le dockerfile avec : expose 3306/tcp

* Mauvaise configuration d'un utilisateur sql donc vérifier si vous avez des droits suffisant sur la base de données. Si besoin voir la partie "Commandes utiles pour la Base de données" dans la documentation



