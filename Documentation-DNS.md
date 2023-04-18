Pour ce service, il y a deux container à maintenir, le resolveur et le soa-interne.

# Resolveur  

Le fichier important dans ce container se trouve ici :  
**/etc/bind**  
Il se nomme **named.conf**.  

### Contenu du fichier named.conf  

![image](https://user-images.githubusercontent.com/115146900/232732543-4930e23e-30fe-4d15-b209-0fac411b96f9.png)  

Ce fichier contient la configuration de base de bind et définie les noms de la zone interne et de la zone inverse.  
Les zone sont de type 'forward', pour diriger toutes les requêtes qu'elle contient vers un autre serveur. Ici, vers le serveur qui se trouve dans le champ 'forwarders'.

# Soa-interne  

Les fichiers important dans ce container se trouve ici :  
**/etc/bind**  
Ils se nomment **named.conf**, **woodytoys.zone**, **woodytoys.reverse.zone**  

### Contenu du fichier named.conf  

![image](https://user-images.githubusercontent.com/115146900/232737596-dad9a220-9dc9-4f6a-b8cb-f677a1a9011f.png)  

Assez similaire au fichier named.conf du resolveur mais, celui-ci empêche la récursion.  
En ce qui concerne les zones, elles sont ici de type 'master'. Ce qui veut dire que le serveur possède une copie principale des données relatives à la zone et sera en mesure de fournir des réponses autoritaire pour cette zone.

### Contenu du fichier woodytoys.zone  

![image](https://user-images.githubusercontent.com/115146900/232737737-2d62e028-90b2-44cf-b3ed-753302895706.png)  

Ce fichier contient un ressource record de type NS qui réfère au nom de la machine qui joue le rôle de name serveur dans le domaine, un glue record qui indique l'adresse du name server du sous-domaine et également plusieurs A record qui traduisent les noms d'hôtes de chaque machines du domaine en adresses ip.

### Contenu du fichier woodytoys.reverse.zone  

![image](https://user-images.githubusercontent.com/115146900/232737887-146b8817-3612-49fa-8178-0a5152c580dc.png)  

Légèrement différent de woodytoys.zone mais cette fois ci, contient des pointer records qui sont le contraire des resources records A. Ils font correspondre les  adresse IP aux noms d'hôte de leur machine.
