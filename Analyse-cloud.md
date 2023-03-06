# Identification des besoins fonctionnels pour l'hébergement des containers
# Identification des besoins techniques découlant de l'étape précédente
# Identification des choix architecturaux à poser :
## Discussion des alternatives possibles
### 1. VPS
Un VPS ou Virtual Private server est une méthode de partitionnement d'un serveur en plusieurs serveurs virtuels indépendants qui ont chacun les caractéristiques d'un serveur dédié, en utilisant des techniques de virtualisation.
### 2. CAAS
Le Containers as a Service (CaaS) est un service basé dans le cloud qui permet aux développeurs de logiciels ainsi qu'aux services informatiques d'importer, d'organiser, d'exécuter, de faire évoluer et de gérer des conteneurs à l'aide de la virtualisation basée sur conteneur.

## Justification du choix posé
Alternatives | Protocoles | Avantages | Inconvénients
--- | ------------- | ---------- | -------------- 
VPS | TCP, DNS, SSH, HTTP/HTTPS | Haute sécurité/Évolutif/Accès racine  | Couteux/Mise à l'échelle difficile
CAAS | TCP, SSH, HTTP/HTTPS | Facilité de déploiement/Léger/Gestion aisée | Intégration avec des ressources externes complexe/Sécurité difficile à intégrer


## Traduction du choix d'architecture en schéma réseau
# Choix des solutions d'hébergement
## Détermination des critères de choix en regard des besoins
-Sécurité
-Accessibilité
-le plus Respectueux de l'environnement possible

## Identification des solutions possibles
## Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
## Présentation du choix et justification de la solution sélectionnée
# Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.
# Bibliographie
https://fr.wikipedia.org/wiki/Serveur_d%C3%A9di%C3%A9_virtuel

https://www.atlassian.com/fr/microservices/cloud-computing/containers-as-a-service

http://geoconfluences.ens-lyon.fr/glossaire/conteneur-conteneurisation#:~:text=En%20effet%2C%20la%20conteneurisation%20offre,m%C3%AAme%20conteneur%20sans%20rupture%20de

https://www.tophebergeur.com/blog/avantages-vps/