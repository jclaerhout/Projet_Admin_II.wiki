# Identification des besoins fonctionnels pour l'hébergement des containers
# Identification des besoins techniques découlant de l'étape précédente
# Identification des choix architecturaux à poser :
## Discussion des alternatives possibles
### 1. VPS
Un VPS ou Virtual Private server est une méthode de partitionnement d'un serveur en plusieurs serveurs virtuels indépendants qui ont chacun les caractéristiques d'un serveur dédié, en utilisant des techniques de virtualisation. [1]
### 2. CAAS
Le Containers as a Service (CaaS) est un service basé dans le cloud qui permet aux développeurs de logiciels ainsi qu'aux services informatiques d'importer, d'organiser, d'exécuter, de faire évoluer et de gérer des conteneurs à l'aide de la virtualisation basée sur conteneur. [2]

## Justification du choix posé
Alternatives | Avantages | Inconvénients 
--- | ------------- | ----------
VPS | Haute sécurité/Évolutif [3]  | Couteux/Mise à l'échelle difficile
CAAS | Portabilité/Évolutivité/Maintenance simplifiée/Rapide & facile à déployer [4] | Intégration avec des ressources externes complexe/Sécurité difficile à intégrer [5]

## Traduction du choix d'architecture en schéma réseau


# Choix des solutions d'hébergement
Nous avons choisit de nous diriger vers une solution d'hébergement VPS car la sécurité était un point important dans la demande du client

## Détermination des critères de choix en regard des besoins
-Sécurité

-Accessibilité

-Le plus Respectueux de l'environnement possible

## Identification des solutions possibles
### 1. Digital Ocean: 
"DigitalOcean est une plateforme d'infrastructure en tant que service (IaaS) de la société du même nom dont le siège est à New York. Il est connu pour sa prise en charge des clusters Kubernetes gérés et de la fonctionnalité « droplets »." [6]

### 2. OVHcloud: 
"OVHcloud Public Cloud propose aux utilisateurs un grand nombre de solutions cloud facturées à l'utilisation. OVH déclare que son infrastructure est configurée de manière simple pour permettre aux entreprises d'exploiter la flexibilité des ressources à la demande pour passer de petits projets à des déploiements à grande échelle." [7]

### 3. Amazon Elastic Compute Cloud (EC2): 
"Amazon Elastic Compute Cloud (Amazon EC2) est un service Web qui fournit une capacité de calcul sécurisée et redimensionnable dans le cloud. Les utilisateurs peuvent lancer des instances avec une variété de systèmes d'exploitation, les charger avec des environnements d'application personnalisés, gérer les autorisations d'accès au réseau et exécuter des images sur plusieurs systèmes." [8]

### 4. Microsoft Azure Virtual Machines: 
"Azure est une plate-forme informatique complète, fournissant une infrastructure cloud, des produits et services, des outils de développement et des innovations dans les données et l'IA. Azure dispose de capacités sur site, hybrides, multicloud et en périphérie qui offrent la flexibilité d'innover n'importe où." [9]

### 5. Google Compute Engine (GCE): 
"Google Compute Engine est un produit d'infrastructure en tant que service (IaaS) de Google Cloud. Il fournit aux machines virtuelles une infrastructure neutre en carbone qui s'exécute sur les mêmes centres de données que Google lui-même utilise." [10]


## Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés


## Présentation du choix et justification de la solution sélectionnée


# Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.
# Bibliographie

[1] https://fr.wikipedia.org/wiki/Serveur_d%C3%A9di%C3%A9_virtuel

[2] https://www.atlassian.com/fr/microservices/cloud-computing/containers-as-a-service

[3] https://www.tophebergeur.com/blog/avantages-vps/

[4] https://www.hpe.com/fr/fr/what-is/caas.html

[5] http://geoconfluences.ens-lyon.fr/glossaire/conteneur-conteneurisation#:~:text=En%20effet%2C%20la%20conteneurisation%20offre,m%C3%AAme%20conteneur%20sans%20rupture%20de

Traduit de l'anglais:

[6] https://www.trustradius.com/products/digitalocean/reviews

[7] https://www.trustradius.com/products/ovhcloud-public-cloud/reviews

[8] https://www.trustradius.com/products/amazon-elastic-compute-cloud-ec2/reviews#overview

[9] https://www.trustradius.com/products/microsoft-azure/reviews#features-scorecard

[10] https://www.trustradius.com/products/google-compute-engine/reviews#features-scorecard








