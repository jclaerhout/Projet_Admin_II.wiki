Justin Hespel Louis 2TL2-3

***

# Analyse des besoins
Dans le cadre du projet, le client souhaite une délocalisation de ses services dans le Cloud. Notre but est de trouver l'hébergeur correspondant le plus à ses besoins.

## Besoins techniques

* Service d'hébergement cloud.
* Connection à distance avec SSH. Un VPN peut être utilisé.
* Besoin de pouvoir migrer facilement d'un hébergeur à l'autre.
* Besoin de pouvoir configurer deux Pare-feux.
* Certains containers doivent pouvoir communiquer entre eux.
* Pouvoir stocker les données en cas de crash de container.
* Pouvoir mettre en place des solutions de sécurité.




# Identification des choix architecturaux à poser :
## Discussion des alternatives possibles
### 1. VPS
Un VPS ou Virtual Private server est une méthode de partitionnement d'un serveur en plusieurs serveurs virtuels indépendants qui ont chacun les caractéristiques d'un serveur dédié, en utilisant des techniques de virtualisation. [1]
### 2. CAAS
Le Containers as a Service (CaaS) est un service basé dans le cloud qui permet aux développeurs de logiciels ainsi qu'aux services informatiques d'importer, d'organiser, d'exécuter, de faire évoluer et de gérer des conteneurs à l'aide de la virtualisation basée sur conteneur. [2]








Alternatives | Avantages | Inconvénients 
--- | ------------- | ----------
VPS | Haute sécurité/Évolutif [3]  | Couteux/Mise à l'échelle difficile
CAAS | Portabilité/Évolutivité/Maintenance simplifiée/Rapide & facile à déployer [4] | Intégration avec des ressources externes complexe/Sécurité difficile à intégrer [5]

## Justification du choix posé

Nous avons choisi d'adopter une solution d'hébergement VPS parce que la sécurité était un aspect important de la demande du client.

# Choix des solutions d'hébergement

## Détermination des critères de choix en regard des besoins
* Sécurité:

Le client souhaite avoir une structure d'hébergement la plus sécurisée possible pour le bien de ses clients et de sa structure interne.

* Accessibilité:

Le client souhaite avoir prise en main facile et une vue globale sur les performances de la solution d'hébergement choisie.

* Développement Durable:

La société WoodyToys possède comme valeur forte le développement durable et pour cela préfèrerait une solution d'hébergement respectueuse de l'environnement.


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

## Comparaison des caractéristiques

Caractéristiques | Digital Ocean [13] | OVHcloud [14] | Amazon EC2 [15] | Azure VPS [16] | Google CE [17]
---------------- | ------------- | -------- | ---------- | --------- | -------------
Payments à l'heure|Oui|Oui|Oui|Oui|Oui
Protection DDOS|Non|Oui|Oui avec frais|Non|Oui
Backups|Oui avec frais|Oui avec frais|Oui avec frais|Non|Oui avec frais
SSH Keys Setup|Oui|Oui|Oui|Oui|Oui
Tableau de bord/suvi|Oui|Non|Oui|Oui|Oui
Firewall|Non|Oui|Oui|Oui|Oui
Shelving|Non|Non|Oui|Oui|Oui


Dans ce tableau, j'ai tenu compte des caractéristiques qui me semblaient les plus importantes pour ce projet.

## Comparaison des tarifs

Tarifs des différents hébergeurs:
* [Digital Ocean](https://www.digitalocean.com/pricing/droplets#general-purpose-droplets)
* [OVHcloud](https://www.ovhcloud.com/en/public-cloud/prices/)
* [Amazon EC2](https://aws.amazon.com/fr/ec2/pricing/on-demand/)
* [Azure VPS](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/#purchase-options)
* [Google Compute Engine](https://cloud.google.com/compute/all-pricing?hl=fr)




## Présentation du choix et justification de la solution sélectionnée

Pour la réalisation du projet nous avons décidés de nous diriger vers Google Compute Engine (GCE). En effet celui-ci propose la solution qui nous parait réunir le plus de qualités en matière de sécurité, d'accessibilité et de développement durable.

Au niveau sécurité Google CE offre une protection DDOS et permet de configurer un firewall au VPS.   
Au point de vue accessibilité google offre une interface de suivi très poussée et comparable à ses compétiteurs. Google offre une connexion SSH a directement à l'utilisateur depuis son interface d'instance de VM. En plus de tout cela il offre une grande documentation (avec tutoriels vidéos en ligne) ce qui permet une plus grande facilité d'utilisation.  
En ce qui concerne le développement durable, semble être l'hébergeur mettant en place le plus de solutions pour le développement durable [11] comparé à ses concurrents.  
Au vus de la myriade d'offres proposées par ces différents hébergeurs il nous est difficile de comparer pleinement leurs tarifs et performances. Par exemple, entre les différents hébergeurs, les performances d'un CPU/vCPU ne vaut pas forcément celle d'un autre car ils n'utilisent pas toujours le même hardware. Bien que le cahier des charges ne fait pas mention du tarif, pour notre projet, il est important de tenir compte du fait que Google offre 400 $ de crédits [12] lors de son essai gratuit pour les étudiants ce qui est d'une grande valeur dans le cadre de notre projet.

Dans la carde de ce projet, Google Compute Engine nous semble être le chois le plus adapté aux besoins de notre client. 













* Shelving et Tarifs

Pour la réalisation du projet nous pensons nous diriger vers Google Compute Engine (GCE) car il semble être l'hébergeur mettant en place le plus de solutions pour le développement durable [11] comparé à ses concurrents. Dans le carde des besoins de notre client, les différences entre les différents services VPS est négligeable, ils proposent les mêmes services à quelques différence près. Il nous est par conséquent difficile de distinguer un hébergeur correspondant mieux aux besoins du client qu'un autre.


![image](https://user-images.githubusercontent.com/93406828/225331324-1c1a8e12-94d4-4c94-8410-57f2f44473fb.png)


# Bibliographie

[1] https://fr.wikipedia.org/wiki/Serveur_d%C3%A9di%C3%A9_virtuel

[2] https://www.atlassian.com/fr/microservices/cloud-computing/containers-as-a-service

[3] https://www.tophebergeur.com/blog/avantages-vps/

[4] https://www.hpe.com/fr/fr/what-is/caas.html

[5] http://geoconfluences.ens-lyon.fr/glossaire/conteneur-conteneurisation#:~:text=En%20effet%2C%20la%20conteneurisation%20offre,m%C3%AAme%20conteneur%20sans%20rupture%20de

Traduit de l'anglais:

[6] https://www.trustradius.com/products/digitalocean/reviews

[7] https://www.trustradius.com/products/ovhcloud-public-cloud/reviews

[8] https://www.trustradius.com/products/amazon-elastic-compute-cloud-ec2/reviews

[9] https://www.trustradius.com/products/microsoft-azure/reviews

[10] https://www.trustradius.com/products/google-compute-engine/reviews

[11] https://www.lebigdata.fr/cloud-computing-ecologique-google-developpement-durable

[12] https://cloud.google.com/compute?hl=fr

Comparaisons caractéristique

[13]https://www.vpsbenchmarks.com/hosters/digitalocean

[14]https://www.vpsbenchmarks.com/hosters/ovhcloud

[15]https://www.vpsbenchmarks.com/hosters/amazon_ec2

[16]https://www.vpsbenchmarks.com/hosters/microsoft_azure

[17]https://www.vpsbenchmarks.com/hosters/google_compute_engine

