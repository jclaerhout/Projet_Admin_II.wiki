Pour ce service, il y a deux container à maintenir, le resolveur et le soa-interne.

# Resolveur  

Le fichier important dans ce container se trouve ici :  
`/etc/bind`  
Il se nomme **named.conf**.  

### Contenu du fichier named.conf  

![image](https://user-images.githubusercontent.com/115146900/232732543-4930e23e-30fe-4d15-b209-0fac411b96f9.png)  

Ce fichier contient la configuration de base de bind et définie les noms de la zone interne et de la zone inverse.

# Soa-interne  

Les fichiers important dans ce container se trouve ici :  
`/etc/bind`  
Ils se nomment **named.conf**, **woodytoys.zone**, **woodytoys.reverse.zone**  

### Contenu du fichier named.conf  

![image](https://user-images.githubusercontent.com/115146900/232737596-dad9a220-9dc9-4f6a-b8cb-f677a1a9011f.png)  

### Contenu du fichier woodytoys.zone  

![image](https://user-images.githubusercontent.com/115146900/232737737-2d62e028-90b2-44cf-b3ed-753302895706.png)  

Ce fichier contient un ressource record de type NS qui réfère au nom de la machine qui joue le rôle de name serveur dans le domaine.  
Il contient également plusieurs glue record qui réfèrent chacun à une machine dans le domaine.

### Contenu du fichier woodytoys.reverse.zone  

![image](https://user-images.githubusercontent.com/115146900/232737887-146b8817-3612-49fa-8178-0a5152c580dc.png)  
