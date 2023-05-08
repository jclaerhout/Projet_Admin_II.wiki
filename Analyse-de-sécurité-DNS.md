# Les biens à protéger  

Le serveur de `SOA externe` : il est situé dans la DMZ et est donc on contact avec l'extérieur. 

# Les vulnérabilités des biens et les menaces qui en découlent  

Le protocole DNS a été conçu avec des préoccupations de sécurité minimes. Plusieurs vulnérabilités du protocole DNS ont par la suite été identifiées. Les principales failles du DNS ont été décrites dans le RFC 3833[1] publié en août 2004.  
Il y a plusieurs classes distinctes de menaces contre le DNS, dont la plupart sont des instances en relation avec le DNS de
problèmes plus généraux, mais dont quelques unes sont spécifiques des particularités du protocole du DNS.  

## **Menaces connues : [1][3]**  

### **Injection d'informations falsifiées dans le DNS**  

Attaques de type "Man in the Middle" : une attaque qui a pour but d'intercepter les communications entre deux parties, sans que ni l'une ni l'autre puisse se douter que le entre elles a été compromis. [4]  
Ici, on dit _DNS spoofing_.

1. **ID spoofing**

Tout d'abord, le spoofing est une technique qui consiste à faire passer des informations falsifié dans une communication en se faisant passer pour l'émetteur. Pour le DNS ID spoofing, lorsqu'une machine veut communiquer avec une autre, il lui faut son adresse IP. Pour ce faire, une requête DNS va être envoyé au serveur DNS. Pour identifier cette requête, un ID va lui être attribué. Seulement, le serveur DNS enverra la réponse à cette requête avec le même ID. L'attaque va donc consister à récupérer ce numéro d'identification pour pouvoir envoyer une réponse falsifiée avant le serveur DNS. Ainsi, la machine initiale utilisera l'adresse IP que l'attaquant voulait qu'elle utilise.  
Le schéma ci-dessous illustre simplement le principe du DNS ID Spoofing :  
![image](https://user-images.githubusercontent.com/115146900/236769937-4e041a63-c141-49e7-a9c6-d97c05a29cbf.png)  

2. **Cache poisoning**



1. Interception de paquet  

Quelques-unes des menaces les plus simples contre le DNS sont différentes formes d'interception de paquets: les attaques par interposition, de l'espionnage des demandes combiné avec des réponses falsifiées qui refoulent la réponse réelle au résolveur,
et ainsi de suite.
Dans la plupart des cas, l'attaquant peut simplement dire à une partie (souvent le résolveur) ce qu'il veut que cette partie croie.

2. Deviner l'identité et prédire l'interrogation (ID spoofing)  

Comme le DNS est beaucoup utilisé sur UDP/IP, il est simple pour un attaquant de générer des paquets qui vont correspondre aux paramètres du protocole de transport. Le champ ID dans l'en-tête DNS est seulement un champ de 16 bits et l'accès de serveur UDP associé au DNS est une valeur bien connue. Il y a donc un trop petit nombre de combinaison possible d'ID et d'accès client pour un client et serveur. Ce n'est pas suffisant pour protéger contre une attaque brute force.

3. Chaînage de noms (cache poisoning)  


4. Trahison d'un serveur de confiance  


5. Déni de service  


6. Négation de nom de domaine authentifiée


7. Caractères génériques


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