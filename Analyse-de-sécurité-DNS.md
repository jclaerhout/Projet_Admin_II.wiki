L'omniprésence du DNS et le manque de contrôle mène à des méthodes pour communiquer et partager des données au-delà des intentions du protocole. Les cybercriminels savent que le DNS est largement utilisé, ce qui rend les solutions de sécurité DNS importantes.
De plus, le DNS n'est pas destiné à l'exfiltration de données, de nombreuses organisations ne surveillent pas leur trafic DNS à la recherche d'activités malveillantes. [7]

# Les biens à protéger  

Le serveur de `SOA externe` : il est situé dans la DMZ et est donc on contact avec l'extérieur. 

# Les vulnérabilités des biens et les menaces qui en découlent  

Le protocole DNS a été conçu avec des préoccupations de sécurité minimes. Plusieurs vulnérabilités du protocole DNS ont par la suite été identifiées. Les principales failles du DNS ont été décrites dans le RFC 3833[1] publié en août 2004.  
Il y a plusieurs classes distinctes de menaces contre le DNS, dont la plupart sont des instances en relation avec le DNS de
problèmes plus généraux, mais dont quelques unes sont spécifiques des particularités du protocole du DNS.  

## **Menaces connues : [1][3]**  

### **Injection d'informations falsifiées dans le DNS**  

Attaques de type "Man in the Middle" : une attaque qui a pour but d'intercepter les communications entre deux parties, sans que ni l'une ni l'autre puisse se douter que le canal de communication entre elles a été compromis. [4]  
Ici, on dit _DNS spoofing_.

1. **ID spoofing** [5]

Pour le DNS ID spoofing, lorsqu'une machine veut communiquer avec une autre, il lui faut son adresse IP. Pour ce faire, une requête DNS va être envoyé au serveur DNS. Pour identifier cette requête, un ID va lui être attribué. Seulement, le serveur DNS enverra la réponse à cette requête avec le même ID. L'attaque va donc consister à récupérer ce numéro d'identification pour pouvoir envoyer une réponse falsifiée avant le serveur DNS. Ainsi, la machine initiale utilisera l'adresse IP que l'attaquant voulait qu'elle utilise.  
Le schéma ci-dessous illustre simplement le principe du DNS ID Spoofing :  
![image](https://user-images.githubusercontent.com/115146900/236769937-4e041a63-c141-49e7-a9c6-d97c05a29cbf.png)  

2. **Cache poisoning** [5]

De base, un serveur DNS n'a à disposition que les liens nom -> ip pour les machines du domaine sur lequel il a autorité. Pour les autres machines, il demande ces liens à d'autre serveurs DNS. Pour économiser le trafic, les serveurs DNS possèdent un cache permettant de garder en mémoire pendant un certain temps le lien entre un nom de machine et son adresse IP. Le DNS Cache Poisoning consiste à corrompre ce cache avec de fausses informations.  

### **Déni de service** [6]  

Une attaque par déni de service (DoS attack pour Denial of Service en anglais) est une attaque informatique ayant pour but de rendre indisponible un service, d'empêcher les utilisateurs légitimes d'un service de l'utiliser [6]. La plupart de ces attaques se font à partir de plusieurs sources.  
--> Attaque par déni de service distribuée.  

Il peut s'agir de : [6]
* l’inondation d’un réseau afin d'empêcher son fonctionnement  
* la perturbation des connexions entre deux machines, empêchant l'accès à un service particulier  
* l'obstruction d'accès à un service pour une personne en particulier  
* également le fait d'envoyer des milliards d'octets à une box internet  

### **Tunnelling DNS**  

Les attaques par tunnel DNS exploitent le protocole DNS pour tunneler les logiciels malveillants et d'autres données via un modèle client-serveur.

L'attaquant enregistre un domaine, tel que badsite.com. Le serveur de noms de domaine pointe vers le serveur de l'attaquant, où un programme malveillant de tunnellisation est installé.
L'attaquant infecte un ordinateur, qui se trouve souvent derrière le pare-feu d'une entreprise, avec un logiciel malveillant. Étant donné que les requêtes DNS sont toujours autorisées à entrer et à sortir du pare-feu, l'ordinateur infecté est autorisé à envoyer une requête au résolveur DNS. Le résolveur DNS est un serveur qui relaie les demandes d'adresses IP vers les serveurs de domaine racine et de niveau supérieur.
Le résolveur DNS achemine la requête vers le serveur de commande et de contrôle de l'attaquant, où le programme de tunnellisation est installé. Une connexion est maintenant établie entre la victime et l'attaquant via le résolveur DNS. Ce tunnel peut être utilisé pour exfiltrer des données ou à d'autres fins malveillantes. Parce qu'il n'y a pas de connexion directe entre l'attaquant et la victime, il est plus difficile de retracer l'ordinateur de l'attaquant.

# Les risques associés pour chaque menace (Risque = probabilité d’occurrence de la menace x impact de la menace)  



# Classement des menaces en fonction du risque  



# Identification des contre-mesures  



# Mise en place des contre-mesures  



# Documentation des risques résiduels  



# Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, …)  



# Sources  

[1] Analyse des menaces pour le système des noms de domaine (DNS), https://datatracker.ietf.org/doc/rfc3833/, consulté le 07/05/2023  
[2] Wikipédia section 'sécurité du DNS', https://fr.wikipedia.org/wiki/Domain_Name_System#S%C3%A9curit%C3%A9_du_DNS, consulté le 07/05/2023  
[3] Point 4. du cours d'administration système et réseau II de V.Van den schriek, https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76291, 
    consulté le 08/05/2023  
[4] Wikipédia définition d'une attaque 'man in the middle', https://fr.wikipedia.org/wiki/Attaque_de_l%27homme_du_milieu, consulté le 08/05/2023  
[5] Le DNS Spoofing : Comment ça marche et comment se protéger?, https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml, consulté le 08/05/2023  
[6] Article Wikipédia sur les attaques par déni de service, https://fr.wikipedia.org/wiki/Attaque_par_d%C3%A9ni_de_service, consulté le 08/05/2023
[7] Qu'est-ce que le tunneling DNS ?, https://www.paloaltonetworks.com/cyberpedia/what-is-dns-tunneling, consulté le 08/05/2023