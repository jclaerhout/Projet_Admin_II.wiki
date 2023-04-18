
## Organisation et contenu des fichiers
### Web
```
Projet_Admin_II/Woodytoys/DMZ/web/
                                 ├── 📜Dockerfile
                                 └── 📂php
                                      └── 📂src
                                           └── 📜index.php
```
Dans le dockerfile du serveur web on recupere l'image php:8.0-apache et installe mysqli
![image](https://user-images.githubusercontent.com/93406828/232753659-fd34f5f9-8a27-4afa-913b-750d69b81483.png)

Dans le fichier index.php on a la page web avec du php. On se connecte à la base de données et on fait un ``SELECT * FROM Produits;`` et on affiche les informations reçues dans un tableau HTML  
![image](https://user-images.githubusercontent.com/93406828/232754350-914b207e-aeb4-434f-91fe-52652ad57b50.png)


### Base de données
```
Projet_Admin_II/Woodytoys/trusted-zone/db/
                                         ├── 📜Dockerfile
                                         └── 📜data.sql
```

Le fichier data.sql pour l'instant est très simpliste. Créé une database avec une table et ajoute des éléments d'exemple dedans.  
![image](https://user-images.githubusercontent.com/93406828/232753339-50b87e00-ded7-43a0-ba8d-3bcfffe62e7b.png)

Le dockerfile de la base de données ne fait que récupérer l'image mysql
![image](https://user-images.githubusercontent.com/93406828/232755129-c6fd3800-e6be-4590-9784-afd373b849ae.png)
