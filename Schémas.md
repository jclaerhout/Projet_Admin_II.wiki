Julien Claerhout - Maxence Demaiffe - Justin Hespel Louis  
**2TL2-3**

# Schéma du réseau WoodyToys  

![Schéma_Woodytoys](https://user-images.githubusercontent.com/115146900/223229564-74943c96-4e7e-4801-8ee2-7dd1ae472b4d.jpg)  

## Explication  

**Zone sécurisé (Trusted zone)**  

Cette zone contient les serveurs qui sont accéssible exclusivement dans le réseau interne.  
Elle en contient deux différents:  
* **Resolveur DNS**  
* **SOA interne**  

**Zone démilitarisée (DMZ)**  

Un sous-réseau séparé du réseau local et isolé de celui-ci ainsi que d'Internet (ou d'un autre réseau) par un pare-feu. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet, et qui n'ont pas besoin d'accéder au réseau local.
Elle contient 3 serveurs différents:  
* **Web**  
* **Mail**  
* **SOA externe**  


**Zone de la base de donnée**  

Zone contenant la base de données. C'est la partie la plus sensible du réseau car elle contient les informations de l'entreprise et des clients. Il est donc impératif qu'elle soit sécurisée.  
Comme elle doit être accessible depuis l'extérieur, on aurait pu la placer dans le DMZ mais cela aurait représenté une grosse faille de sécurité! On a donc préféré la placer dans la DMZ mais cela aurait représenté une grosse faille de sécurité! On a donc préféré la placer dans une zone à part protégé par un pare-feu supplémentaire.  

**Zone Woodytoys**  

Cette zone reprend tout les sous-réseaux de l'entreprise woodytoys

***

# Schéma de l'infrastructure de conteneurisation  

![Schéma Infrastrucure](https://user-images.githubusercontent.com/115147258/223396389-af83d531-afed-47af-9840-ab256bede420.jpg)  

## Explication  

*  Explication du schéma de l'infrastructure de conteneurisation   

Les différents réseaux / sous-réseaux sont dans des Docker Network afin d'isoler les conteneurs. Le Firewall est connecté à tout les réseaux et permet de gérer leurs utilisation globale.


