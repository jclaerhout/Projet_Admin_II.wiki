# Organisation et contenu des fichiers
## Mail
```
Projet_Admin_II/Woodytoys/dmz/mail/
                                 ├── 📜Dockerfile
                                 └── 📂dovecot
                                 └── 📂postfix
                                 └── 📂ssl
                                 └── 📂user
```
## Dockerfile   
![image](https://user-images.githubusercontent.com/115147258/235795012-b1eb5a1e-fac7-4627-bf44-0b6f1dafa79a.png)   

## Démarrage du mail   
* Utiliser la commande `docker-compose up -d`   

## Configuration des services     
* Configuration de postfix :   
La configuration de postfix a lieux dans le fichier `main.cf`   
![image](https://user-images.githubusercontent.com/115147258/235797439-e5e67e85-0a8f-4ba3-8a02-dde421d25ec0.png)
    

