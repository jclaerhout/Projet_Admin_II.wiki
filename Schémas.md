Julien Claerhout - Maxence Demaiffe - Justin Hespel Louis  
**2TL2-3**

# Schéma du réseau WoodyToys  

![Schéma_Woodytoys drawio](https://user-images.githubusercontent.com/115146900/226847200-8cce29c8-d320-43ea-8a48-100918f1f21f.png)

## Explication  

**Zone sécurisé (Trusted zone)**  

Cette zone contient les serveurs interne et de confiances protégé par un firewall.  
Elle contient ces trois services:   

* **Resolveur DNS**  
* **SOA interne**  
* **Web interne (ERP)**  

**Zone démilitarisée (DMZ)**  

Un sous-réseau séparé du réseau local et isolé de celui-ci ainsi que d'Internet (ou d'un autre réseau) par un pare-feu. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet, et qui n'ont pas besoin d'accéder au réseau local.
Elle contient 3 serveurs différents:  

* **Web externe**  
* **Mail**  
* **SOA externe**  

**Zone base de données**  

La partie la plus sensible du réseau car elle contient les informations de l'entreprise et des clients. Il est donc impératif qu'elle soit sécurisée.  
Comme plusieurs serveurs doivent accéder à la base de données, venant de différentes zones (DMZ, Trusted Zone), il importe de l'isoler dans une zone séparée, avec des pare-feux adéquat, ce que nous avons décider de faire.
On ne peut pas la placer dans le DMZ car cela aurait représenté une grosse faille de sécurité et ce n'est pas non plus une bonne idée de la mettre en Trusted Zone, car cette dernière recevrait alors du trafic en provenance de la DMZ, donc potentiellement dangereux.   

**Zone Woodytoys**  

Cette zone reprend tout les sous-réseaux de l'entreprise woodytoys.  

**Firewall**  

Nous avons choisi de mettre 2 firewalls pour protéger les services internes et la zone woodytoys de l'extérieur. Grâce à cela, l'on évite de faire passer les requêtes internes par le firewall exposé à internet.

***

# Schéma de l'infrastructure de conteneurisation  
 
![Schéma-infra drawio (2)](https://github.com/jclaerhout/Projet_Admin_II/assets/93406828/639e092c-3f16-47ce-8095-45a42a8a100f)


## Explication  

* Réseaus et zones  

> 3 Réseaux:  
1. Entre l'ISP et le firewall externe. Son rôle est d'isoler notre installation de l'exterieur pour des raisons de sécurité. 
2. Le réseau interne qui est composé de la zone base de données et de la zone sécurisée.  
3. Le réseau qui contient la DMZ qui à un accés externe à notre système grâce à sa connection au firewall externe.  

> 4 zones (Docker network):  
1. La zone démilitarisé (DMZ network)
2. La zone de confiance (trusted network)
3. La zone base de données (database network)
4. La zone Woodytoys (Woodytoys zone)

> 2 Firewall
1. Firewall du VPS
2. Firewall Docker

*  Explication  

Le schéma montre comment les conteneurs Docker sont configurés sur le VPS (Virtual Private Server). Les Docker networks sont utilisés pour isoler les conteneurs dans différents réseaux. Chaque conteneur peut interagir avec les autres conteneurs connectés au même réseau, et peut potentiellement atteindre un autre réseau avec un routage correspondant. On isoles donc les différent services/applications afin d'avoir une meilleure sécurité globale et permet de facilement ajouter au projet étant donné qu'une nouvelle application est rajoutée tout en étant isolés. Chaque partie étant indépendante dans son propre conteneur, les tests et avancement sur le projet seront plus sur et simple d'implémentation.


