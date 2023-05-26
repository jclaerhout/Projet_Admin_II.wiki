# **Partie interne**

## Fichier de configuration

Pour ce service, il y a deux containers à maintenir et les fichiers de configuration s'y trouvent. Le résolveur et le soa-interne.

## Resolveur  

Le fichier important dans ce container se trouve ici :  
`/etc/bind`  
Il se nomme **named.conf**.  

### Contenu du fichier `named.conf ` 

![image](https://user-images.githubusercontent.com/115146900/232732543-4930e23e-30fe-4d15-b209-0fac411b96f9.png)  

Ce fichier contient la configuration de base de bind et définit les noms de la zone interne et de la zone inverse.  
Les zones sont de type 'forward', pour diriger toutes les requêtes qu'elle contient vers un autre serveur. Ici, vers le serveur qui se trouve dans le champ 'forwarders'.  

### Dockerfile  

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115146900/e41d908c-9966-45e2-9dfd-996336bf1d9c)

Un simple fichier docker qui prend une image ubuntu/bind9. Les commandes "RUN" servent à installer bind et quelques utilitaires qui servent au test de la configuration du conteneur. La commande "COPY" sert à fournir la configuration bind qui l'on à paramétré dans le fichier `named.conf` ci-dessus.  
Pour finir, avec la commande "CMD" on lance le service bind.  

## Soa-interne  

Les fichiers important dans ce container se trouve ici :  
`/etc/bind`  
Ils se nomment **named.conf**, **woodytoys.zone**, **woodytoys.reverse.zone**  

### Contenu du fichier `named.conf ` 

![image](https://user-images.githubusercontent.com/115146900/232737596-dad9a220-9dc9-4f6a-b8cb-f677a1a9011f.png)  

Assez similaire au fichier named.conf du résolveur mais, celui-ci empêche la récursion.  
En ce qui concerne les zones, elles sont ici de type 'master'. Ce qui veut dire que le serveur possède une copie principale des données relatives à la zone et sera en mesure de fournir des réponses autoritaires pour cette zone.

### Contenu du fichier `woodytoys.zone`  

![image](https://user-images.githubusercontent.com/115146900/232737737-2d62e028-90b2-44cf-b3ed-753302895706.png)  

Ce fichier contient un ressource record de type NS qui réfère au nom de la machine qui joue le rôle de name serveur dans le domaine, un glue record qui indique l'adresse du name server du sous-domaine et également plusieurs A record qui traduisent les noms d'hôtes de chaque machine du domaine en adresses ip.

### Contenu du fichier `woodytoys.reverse.zone ` 

![image](https://user-images.githubusercontent.com/115146900/232737887-146b8817-3612-49fa-8178-0a5152c580dc.png)  

Légèrement différent de woodytoys.zone mais cette fois-ci, contient des pointer records qui sont le contraire des resources records A. Ils font correspondre les  adresses IP au nom d'hôte de leur machine.  

### Dockerfile  

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115146900/28bdf21b-6c79-4fe6-a657-a17ea131bdb0)  

Comme pour le resolver, un simple fichier docker qui prend une image ubuntu/bind9. Les commandes "RUN" servent à installer bind et quelques utilitaires qui servent au test de la configuration du conteneur. Les commande "COPY" servent à fournir la configuration bind et les configurations des différentes zones. Donc les fichiers `named.conf` - `woodytoys.zone` - `woodytoys.reverse.zone` décrient ci-dessus.   
Pour finir, avec la commande "CMD" on lance le service bind.  

***  
# **Partie public**

## Fichier de configuration

## Soa-externe

Les fichier importants dans ce container se trouvent ici :  
`/etc/bind`

### Contenu du fichier `named.conf`  

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115146900/1e49935b-2716-4c6e-9ef0-f79492e17ee1)

Comme pour la partie interne, ce fichier contient la configuration de base de bind et définit le nom de la zone externe.
La zone est de type 'master', car c'est sur ce serveur que seront géré les requêtes.  

Quelques options à préciser :  
* **allow-query { any; };** --> autorise n'importe qui à joindre notre système DNS.  
* **allow-transfer { none; };** --> Empêche le transfert de zone car qu'il n'y a qu'un serveur pour cette zone.  
* **allow-recursion { none; }; recursion no;** --> Empêche la récursion pour éviter les attaque DDOS. Très important niveau sécurité!  
* **dnssec-validation yes**; --> Active le DNSSEC. Système qui garantit l'intégrité et l'authenticité des réponses DNS en utilisant des signatures numériques.  

### Contenu du fichier `l2-3.ephec-ti.be`  

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115146900/0e064a44-2e31-4ae2-bf37-60731d305c6d)

Ce fichier contient un ressource-record de type NS qui réfère au nom de la machine qui joue le rôle de name-serveur dans le domaine, un glue-record qui indique l'adresse du name-server du sous-domaine et également plusieurs A record qui traduisent les noms d'hôtes de chaque machine du domaine en adresses IP. Il y a également 3 CNAME-record pour la configuration du système de messagerie.  
Pour finir, les deux dernière ligne servent à fournir à la zone deux clés public qui servent à signer la zone pour la mise en place du DNSSEC.  

## Implémentation de DNSSEC  

**1. Activation de DNSSEC**  
Comme mentionné ci-dessus, il faut ajouter la ligne `dnssec-validation yes` dans la config Bind(named.conf).

**2. Générer une paire de clé ZSK(zone signing key) et KSK(key signing key)**  
Pour cela, on utilise ces commandes :  
**ZSK** : `dnssec-keygen -a <ALGORITHM> -b <BITS> -n ZONE <ZONENAME>`  
**KSK** : `dnssec-keygen -f KSK -a <ALGORITHM> -b <BITS> -n ZONE <ZONENAME>`  
Cela vous génère deux paires de clés : 
* Deux clés publiques (*.key)
* Deux clés privée (*.private)

**3. Ajout des clés publique dans le fichier de zone**  
Il suffit d'ajouter deux lignes à votre fichier de zone que vous souhaitez signer :  
`$INCLUDE clépubliqueZSK.key`  
`$INCLUDE clépubliqueKSK.key`  

**4. Signez votre zone**  
Pour ce faire, il faut utiliser cette commande :  
`dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o <zonename> -t <zonefilename>`  
Cela vous créera un nouveau fichier zone nommé comme le précédent mais cette fois-ci avec l'extension `.signed`  
La zone est maintenant sécurisé.

**5. Dire à votre configuration d'utiliser la zone signée**  
Ca se passe dans le fichier `named.conf` du SOA.  
A l'endroit de définition de la zone il faut simplement le indiqué l'emplacement de la zone signée et non plus celui de la zone non sécurisée.  
Comme ceci :  

![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115146900/de6a9531-cebd-4602-8b7c-cebd41b91386)  

Si ces explications ne vous suffise pas, voici un tutoriel complet : [DNSSEC implementation tutorial](https://computingforgeeks.com/secure-bind-dns-server-with-dnssec-keys/)  

Et enfin pour vérifier si DNSSEC est bien configuré sur une zone il existe différents outils :  
[DNSSEC Analyser](https://dnssec-analyzer.verisignlabs.com/)  
[MXtoolbox](https://mxtoolbox.com/SuperTool.aspx)  

# Commandes utiles pour le service DNS  

**Ajouter**
* Ajout d'un serveur : il faut ajouter une ligne dans le fichier de zone et redémarrer
commande : "nom serveur" IN "type d'adresse" "ip"  
* Ajout d'une zone : 
    - Ajout des spécifications de la zone dans les fichiers `named.conf` du resolver et du soa.  
    - Création des fichiers zone dans le soa.

**Supprimer**
* Suppression d'un serveur : il faut retirer la ligne qui concerne le serveur dans le fichier de zone et redémarrer

**Modifier**
* Modifier un serveur : modifier la ligne qui concerne le serveur dans le fichier de zone et redémarrer

# Troubleshooting  

## Collecte d'information pour localiser le problème  

### Commandes :

* Vérifier la connexion entre deux entités à l'aide de la commande : `ping [service IP]` [man page ping](https://linux.die.net/man/8/ping)
* Effectuer des requêtes DNS à l'aide de la commande : dig -> utilisation : `dig @[10.0.0.3] [nom-de-domaine]` [man page dig](https://linux.die.net/man/1/dig)
* Vérifier si les ports sont bien ouvert : `nmap` -> utilisation : `nmap localhost` [man page nmap](https://linux.die.net/man/1/nmap)
* Regarder si les services tournent `sudo service --status-all`  

### Configs :

* Vérifier les configs de bind: `named-checkconf /etc/bind/named.conf` [man page checkconf](https://linux.die.net/man/8/named-checkconf)
* Vérifier les configs de zone: `named-checkzone [nom de zone] [nom du fichier de zone]` [man page checkzone](https://linux.die.net/man/8/named-checkzone)  

### Logs :  

* `docker logs [nom du container]`  

# Erreurs fréquentes  
  
* Oubli de mettre un point à la fin de chaque FQDN  
  => cause une répétition du nom de domaine à la fin du FQDN erroné

* Oubli de l'ouverture des ports UDP et TCP du port 53 pour le container DNS du service bind9  
  => le service n'est pas joignable car le port est fermé (ou déjà utilisé par un autre service) et donc inaccessible.
  Pour ouvrir les ports il faut les définir dans le docker-compose à l'aide de la directive: ports: - "53:53/tcp" - "53:53/udp" ou bien dans le 
  Dockerfile avec : expose 53/udp et expose 53/tcp

* Mauvaise utilisation de la variable $ORIGIN qui permet de définir un alias  
  => Rends la configuration du fichier de zone hors zone et ne fournit pas le résultat attendu  
  L'ORIGIN n'est pas une directive indispensable, elle sert à définir un ALIAS pour nommer le SOA du DNS et réutiliser ce nommage facilement dans le 
  fichier de zone à l'aide d'un « @ ». Ici nous avons fait le choix de ne pas l'utiliser.  

* La délégation du DNS n'est pas effectuée sur la zone mère  
  => Le service ne peut être opérationnel en ligne et est donc inutilisable. Il faut donc le rajouter à la zone mère sous la forme suivante :

  [sous domaine] IN NS [ns.(nomdedomaine)].  
  [ns.(nomdedomaine)]. IN A [adresse IP du SOA externe]   


[Documentation Bind9](https://doc.ubuntu-fr.org/bind9)