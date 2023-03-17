Julien Claerhout - Maxence Demaiffe - Justin Hespel Louis  
**2TL2-3**

# Schéma du réseau WoodyToys  

![Schéma_Woodytoys drawio (2)](https://user-images.githubusercontent.com/93406828/225556340-2cd451a6-3b50-4c6b-a893-d8225998579d.png)

## Explication  

**Zone sécurisé (Trusted zone)**  

Cette zone contient les serveurs de confiances protégé par un firewall.  
Elle contient ces trois services:   

* **Resolveur DNS**  
* **SOA interne**  
* **Base de données**  

Précision pour la base de données : La partie la plus sensible du réseau car elle contient les informations de l'entreprise et des clients. Il est donc impératif qu'elle soit sécurisée.  
Comme elle doit être accessible depuis l'extérieur, on aurait pu la placer dans le DMZ mais cela aurait représenté une grosse faille de sécurité! On a donc préféré la placer dans la zone sécurisé protégé par un pare-feu supplémentaire. 

**Zone démilitarisée (DMZ)**  

Un sous-réseau séparé du réseau local et isolé de celui-ci ainsi que d'Internet (ou d'un autre réseau) par un pare-feu. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet, et qui n'ont pas besoin d'accéder au réseau local.
Elle contient 3 serveurs différents:  

* **Web**  
* **Mail**  
* **SOA externe**  

**Zone Woodytoys**  

Cette zone reprend tout les sous-réseaux de l'entreprise woodytoys.  

**Firewall**  

Nous avons choisi de mettre 2 firewalls dans pour protéger les services internes et la zone woodytoys de l'extérieur. Grâce à cela, l'on évite de faire passer les requêtes internes par le firewall exposé à internet.

***

# Schéma de l'infrastructure de conteneurisation  

![Schéma-infra](https://user-images.githubusercontent.com/115146900/225709932-25c00bc9-8158-4bd1-9478-facde109f06f.png)  

## Explication  

* Réseaus et zones  

> 3 Réseaux:  
1. Entre le switch layer 3 et le firewall externe. Son rôle est d'isoler notre installation de l'exterieur pour des raisons de sécurité. 
2. Le réseau interne qui est composé de la zone woodytoys et de la zone sécurisée.  
3. Le réseau qui contient la DMZ qui à un accés externe à notre système grâce à sa connection au switch layer 3.  

> 3 zones (Docker network):  
1. La zone démilitarisé (DMZ)
2. La zone de confiance (trusted zone)
3. La zone woodytoys

*  Explication  

Le schéma montre comment les conteneurs Docker sont configurés sur le VPS (Virtual Private Server). Les Docker networks sont utilisés pour isoler les conteneurs dans différents réseaux. Chaque conteneur peut interagir avec les autres conteneurs connectés au même réseau (DMZ/Trusted Zone/Zone Woodytoys), et peut potentiellement atteindre un autre réseau avec un routage correspondant. On isoles donc les différent services/applications afin d'avoir une meilleure sécurité globale et permet de facilement ajouter au projet étant donné qu'une nouvelle application est rajoutée tout en étant isolés. Chaque partie étant indépendante dans son propre conteneur, les tests et avancement sur le projet seront plus sur et simple d'implémentation.


