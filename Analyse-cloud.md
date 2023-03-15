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




# Identification des choix architecturaux
## Discussion des alternatives possibles
### 1. VPS
Un VPS ou Virtual Private server est une méthode de partitionnement d'un serveur en plusieurs serveurs virtuels indépendants qui ont chacun les caractéristiques d'un serveur dédié, en utilisant des techniques de virtualisation. [1]
### 2. CAAS
Le Containers as a Service (CaaS) est un service basé dans le cloud qui permet aux développeurs de logiciels ainsi qu'aux services informatiques d'importer, d'organiser, d'exécuter, de faire évoluer et de gérer des conteneurs à l'aide de la virtualisation basée sur conteneur. [2]



Alternatives | Avantages | Inconvénients 
--- | ------------- | ----------
VPS | Évolutif [3] / Niveau de contrôle le plus élevé sur l'infrastructure[19]  | Nécessite une configuration et une maintenance pratiques / Seul responsable de la sécurité nos données[19]
CAAS | Portabilité/Évolutivité/Maintenance simplifiée / Rapide & facile à déployer [4] | Sécurité difficile à intégrer[5] / Les risques de sécurité des conteneurs peuvent augmenter lorsqu'ils utilisent le CaaS, car ils partagent le même noyau avec l'OS [19] 

## Justification du choix posé

Nous avons choisit une solution d'hébergement VPS parce que la sécurité était un aspect important de la demande du client.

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

Pour la réalisation du projet, nous avons décidés de nous diriger vers Google Compute Engine (GCE). En effet, celui-ci, propose la solution qui nous parait réunir le plus de qualités en matière de sécurité, d'accessibilité et de développement durable.

Au niveau sécurité, Google CE offre une protection DDOS et permet de configurer un firewall au VPS.   
Au point de vue accessibilité, google offre une interface de suivi très poussée et comparable à ses compétiteurs. Google offre une connexion SSH directement pour l'utilisateur depuis son interface d'instance de VM. En plus de tout cela, il offre une grande documentation (avec tutoriels vidéos en ligne) ce qui permet une plus grande facilité d'utilisation.  
En ce qui concerne le développement durable, GCE semble être l'hébergeur mettant en place le plus de solution [11] comparé à ses concurrents et possèdes des régions à faibles émissions de CO2[18]

Au vus de la myriade d'offres proposées par les différents hébergeurs, il nous est difficile de comparer pleinement leurs tarifs et performances. Par exemple, entre eux, les performances d'un CPU/vCPU ne vaut pas forcément celle d'un autre car ils n'utilisent pas toujours le même hardware. Bien que le cahier des charges ne fait pas mention du tarif, il est important de tenir compte du fait que Google offre 400 $ de crédits [12] lors de son essai gratuit pour les étudiants, ce qui est d'une grande valeur dans le cadre de notre projet.

En conclusion, Google Compute Engine nous semble être le choix le plus adapté aux besoins de notre client. 


# Bibliographie

[1] Wikipedia,  [Serveur Dédié Virtuel](https://fr.wikipedia.org/w/index.php?title=Serveur_d%C3%A9di%C3%A9_virtuel&oldid=198196458), version du 29 octobre 2022, consulté le 05/03/2023

[2] Ian Buchanan, Atlassian, [Qu'est-ce le Containers as a Service ?](https://www.atlassian.com/fr/microservices/cloud-computing/containers-as-a-service), consulté le 05/03/2023

[3] Jacques Tremblay, Top Hébergeur Web, [Les avantages des VPS](https://www.tophebergeur.com/blog/avantages-vps/), consulté le 05/03/2023

[4] HPE, [Conteneurs as-a-service (CaaS)](https://www.hpe.com/fr/fr/what-is/caas.html), consulté le 05/03/2023

[5] David Linthicum, LeMagIT, [Comprendre les enjeux des containers-as-a-service](https://www.lemagit.fr/conseil/Comprendre-les-enjeux-des-containers-as-a-service#:~:text=Caas%20%3A%20quels%20sont%20les%20inconv%C3%A9nients,sur%20d'autres%20plateformes%20Cloud), consulté le 15/03/2023

[6] TrustRadius, [DigitalOcean Reviews & Ratings](https://www.trustradius.com/products/digitalocean/reviews), consulté le 05/03/2023

[7] TrustRadius, [OVHcloud Reviews & Ratings](https://www.trustradius.com/products/ovhcloud-public-cloud/reviews), consulté le 05/03/2023

[8] TrustRadius, [Amazon Elastic Compute Cloud Reviews & Ratings](https://www.trustradius.com/products/amazon-elastic-compute-cloud-ec2/reviews), consulté le 05/03/2023

[9] TrustRadius, [Microsoft Azure Reviews & Ratings](https://www.trustradius.com/products/microsoft-azure/reviews), consulté le 05/03/2023

[10] TrustRadius, [Google Compute Engine & Ratings](https://www.trustradius.com/products/google-compute-engine/reviews), consulté le 05/03/2023

[11] Joarson, LeBigData, [Cloud computing écologique : Google s’engage sur le développement durable de ses data centers](https://www.lebigdata.fr/cloud-computing-ecologique-google-developpement-durable), consulté le 05/03/2023

[12] Compute Engine, [Page d'inscription à l'essai gratuit de GCE](https://cloud.google.com/compute?hl=fr), consulté le 05/03/2023

[13] VPSBenchmarks, [DigitalOcean VPS Review](https://www.vpsbenchmarks.com/hosters/digitalocean), consulté le 15/03/2023

[14] VPSBenchmarks, [OVHcloud VPS Review](https://www.vpsbenchmarks.com/hosters/ovhcloud), consulté le 15/03/2023

[15] VPSBenchmarks, [Amazon EC2 VPS Review](https://www.vpsbenchmarks.com/hosters/amazon_ec2), consulté le 15/03/2023

[16] VPSBenchmarks, [Microsoft Azure VPS Review](https://www.vpsbenchmarks.com/hosters/microsoft_azure), consulté le 15/03/2023

[17] VPSBenchmarks, [Google Compute Engine VPS Review](https://www.vpsbenchmarks.com/hosters/google_compute_engine), consulté le 15/03/2023

[18] Google Cloud, [Google Cloud Region Picker](https://cloud.withgoogle.com/region-picker/), consulté le 15/03/2023

[19] Google Cloud, [PaaS vs IaaS vs SaaS: What's the difference?](https://cloud.google.com/learn/paas-vs-iaas-vs-saas), consulté le 15/03/2023
