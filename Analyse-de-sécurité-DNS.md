Julien Claerhout 2TL2-3  
  
Démonstration [vidéo](https://ephec-my.sharepoint.com/:v:/g/personal/he202145_students_ephec_be/EeqNL_SjtWJLjxXC8IBwkgIBe2BYbPAW5rkhs0tsTcWzpg?e=5TmY4h) de bonne implémentation du DNSSEC.  

***


L'omniprésence du DNS et le manque de contrôle mène à des méthodes pour communiquer et partager des données au-delà des intentions du protocole. Les cybercriminels savent que le DNS est largement utilisé, ce qui rend les solutions de sécurité DNS importantes.
De plus, le DNS n'est pas destiné à l'exfiltration de données, de nombreuses organisations ne surveillent pas leur trafic DNS à la recherche d'activités malveillantes. [7]

# Les biens à protéger  

Nous avons le `résolveur`, le `soa interne` et le `soa externe` à protéger.  

Ce qu'il faut protéger dans ces services :  

* Les **zones DNS** car elles contiennent des enregistrements DNS qui lie des noms de domaine à des adresses IP. Ces informations ne doivent évidement pas être publiques.

* Les **configurations de ces services**. Ces configurations contiennent des informations sur l'utilisation des serveurs DNS.  

* Les **enregistrements DNS**: Les enregistrements DNS contiennent des informations sur les noms de domaine, les adresses IP et les enregistrements de messagerie.

* Les **informations d'identification**: Les informations d'identification permettent de se connecter au serveur qui contient le dns et faire d'éventuelle modification.

# Les vulnérabilités des biens et les menaces qui en découlent  

Le protocole DNS a été conçu avec des préoccupations de sécurité minimes. Plusieurs vulnérabilités du protocole DNS ont par la suite été identifiées. Les principales failles du DNS ont été décrites dans le RFC 3833[1] publié en août 2004.  
Il y a plusieurs classes distinctes de menaces contre le DNS, dont la plupart sont des instances en relation avec le DNS de
problèmes plus généraux, mais dont quelques unes sont spécifiques des particularités du protocole du DNS.  

## **Menaces connues :**  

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

Une attaque par déni de service (DoS attack pour Denial of Service en anglais) est une attaque informatique ayant pour but de rendre indisponible un service, d'empêcher les utilisateurs légitimes d'un service de l'utiliser [6].  
Il y a deux types d'attaques par déni de service :  
* Attaque à partir d'une seule source --> attaques par déni de service **non distribuées**.  
* Attaque à partir de plusieurs sources --> attaque par déni de service **distribuée**.  
La plupart des attaques se font par déni de service distribuée.    

Il peut s'agir de : [6]
* L’inondation d’un réseau afin d'empêcher son fonctionnement.  
* La perturbation des connexions entre deux machines, empêchant l'accès à un service particulier.  
* L'obstruction d'accès à un service pour une personne en particulier.  
* Egalement le fait d'envoyer des milliards d'octets à une box internet.  

### **Tunnelling DNS** [3][7]  

Les attaques par tunnel DNS exploitent le protocole DNS pour tunneler les logiciels malveillants et d'autres données via un modèle client-serveur.
Ici, le dns va servir au contournement de Firewall. Comme mentionné dans l'intro de cette analyse, le DNS est considéré comme du traffic sans transport de données, il n'est donc pas toujours surveillé et il est souvent autorisé à traverser les firewalls. Les cybercriminels peuvent du coup utiliser ces messages normalement inoffensifs pour établir des communications avec des machines infestées derrière des firewall.

### **Vulnérabilités de Bind9**  

Tout logiciel est susceptible d'avoir des vulnérabilités à un moment ou un autre de son existence et ces vulnérabilités peuvent permettre d’entrer dans le serveur physique.

# Les risques associés pour chaque menace  

| Menaces                                            | Probabilité | Impact | Estimation du risque | Contre-mesures                                                                                                                                      |
|----------------------------------------------------|-------------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| ID spoofing                         | Moyenne     | Elevé         | Moyen à élevé |  Mise en place de DNSSEC                                         |
| Cache poisoning                     | Moyenne     | Moyen         | Moyen         |  Mise en place de DNSSEC                                         |
| Attaques par déni de service (DDoS) | Moyen       | Elevé         | Elevé         |  Pare-feu anti-DDoS et empêcher les requêtes récursives          |
| Tunneling DNS                       | Moyenne     | Moyen         | Faible        |  Blocage des nom de domaine de mauvaise réputation               |
| Vulnérabilité de Bind9              | Faible      | moyen à Élevé | Moyen         |  Maj régulière et blocage d'accès au fichier de conf logiciel    |

* **DNS spoofing :**  
_Usurpation d'identité_ (ID spoofing décrit ci-dessus)   
-> Les attaquants peuvent utiliser cette technique pour contourner les mesures de sécurité et accéder à des ressources réservées aux utilisateurs autorisés.  
_Pollution de cache_ (cache poisoning décrit ci-dessus)  
-> Les utilisateurs peuvent être redirigés vers des sites malveillants ou des ressources non autorisées, ce qui peut entraîner des pertes financières ou des violations de données.

* **Déni de service :**  
_Interruption des services_  
-> Les sites Web peuvent devenir inaccessibles, les transactions en ligne peuvent échouer, et les communications peuvent être interrompues.  
_Perte financière_  
-> Due au interruption des services.  
_Utilisation frauduleuse_  
-> Peut être utilisées comme une technique de diversion pour d'autres activités frauduleuses. Le vol de données ou l'installation de logiciels malveillants.  

* **Tunneling DNS :**  
_Exfiltration de données_  
-> Exfiltration de donnée d'une organisation hors de sont réseau. Informations sur des clients, données financières, propriétés intellectuelles...  
_Perturbation du réseau_  
-> Les requêtes DNS liées au tunneling peuvent causer une surcharge du réseau et perturber des services.  

* **Vulnérabilité de Bind9 :**
Les vulnérabilités de logiciel peuvent être utilisées pour accéder à un serveur DNS et donc accéder à des informations d'une quelconque entreprise. Il y a des risques de serveur down ce qui stopperait toute utilisation des services par les utilisateurs .

# Classement des menaces en fonction du risque  

* **Risque élevé** :  
Attaques de déni de service (DDoS)  

* **Risque moyen** :  
ID spoofing  
Cache poisoning  
Vulnérabilité de Bind9  

* **Risque faible** :  
Tunneling DNS  

# Identification des contre-mesures [3]  

###  Contre-mesure globale  
* Une architecture DNS sécurisée (minimise l'exposition des ressources DNS)  
* Mettre à jour régulièrement les services DNS  
* Configuration de DNSSEC : garantit l'intégrité et l'authenticité des réponses DNS en utilisant des signatures numériques  
* Configurer le serveur DNS pour qu'il résolve que les noms des machines du domaine sur lequel il a autorité  

### Contre-mesure déni de service [6]   
* Filtrage anti-DDoS (firewall)  
* Empêcher les requêtes récursives 

### Contre-mesure DNS spoofing [5]  
* Configuration du DNSSEC  
* Limiter le cache  
* Suppression régulière des caches DNS  
* Vérifier que le cache ne garde pas des enregistrements additionnels  
* La diminution des TTL  

### Contre-mesure tunneling DNS [7]   
* Blocage des noms de domaine en fonction de la réputation connue ou du danger perçu.  

### Contre-mesure vulnérabilité de Bind9  
* Mise à jour régulière de BIND9  
* limitation d'accès au logiciel et à ses fichiers de configuration  

# Mise en place des contre-mesures  

Pour la mise en place des contre-mesures, ce qui sera important au départ sera d'avoir une bonne architecture DNS sécurisée. Elle permettra de minimiser l'exposition des ressources DNS.  Elle nécessite une séparation stricte entre les zones publiques et les zones internes.  

Ensuite, on va implémenter DNSSEC.  Il faut le configurer à deux niveaux : [3] 

1. Au niveau des résolveurs, qui doivent effectuer la validation des records qu'ils reçoivent, et refuser ceux dont la validation n'aboutit pas. 

2. Au niveau du SOA public, en effectuant les étapes suivantes :  
* Générer les clés KSK et ZSK  
* Faire signer le hash de la KSK par l'autorité parente.  
* Chiffrer les RRs de la zone en utilisant la ZKS, et ajouter les signatures (RRSIG) dans la zone.  
* Chiffrer la ZSK publique avec la KSK privée, et publier la ZSK signée ainsi que la KSK publique dans la zone, sous forme de RRs DNSKEY.  

Tutoriel d'implémentation DNSSEC avec Bind9 : [tuto DNSSEC](https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/ )    

Pour se protéger des attaques par déni de service, l'on mettra en place des pare-feu anti-DDoS, mais il faut surtout s'assurer que le soa public n'accepte pas de requête récursive.  

**Dans le fichier named.conf**  

* Empêcher la récursion  
`allow-recursion { none; }; recursion no;`  

* Empêcher le transfert de zone  
`allow-transfer { none; };`  

Le dernier point qu'il reste à couvrir, c'est la confidentialité des échanges DNS. En effet, grâce à DNSSEC, l'intégrité et l'authenticité de ces échanges sont garanties mais pas la confidentialité. L'on va donc `chiffrer` le trafic DNS.  

Pour ce faire, il y a deux solutions : `DoH`(DNS over HTTPS) et `DoT`(DNS over TLS).  
Nous avons choisi d'utiliser le DoH car il utilise le port 443 qui est bien connu, contrairement au DoT qui utilise le port TCP 853 qui n'est pas encore bien reconnu au niveau des équipements intermédiaires tels que les firewalls.  
Donc, nos messages DNS seront encapsulés dans des requêtes HTTP, elles-mêmes encapsulaient dans du TLS.  
Grâce à cela, la confidentialité du DNS sera garantie!  

### Pour résumer, les différentes contre-mesures qui seront implémentées sont :  
* Bonne architecture DNS sécurisée
* DNSSEC
* Pare-feu anti-DDoS et pas de requêtes récursive sur le soa public
* DoH

### Comment vérifier que les contre-mesures à implémenter le sont effectivement?  
Vérification de configuration de DNSSEC: [DNSSEC analyser](https://dnssec-analyzer.verisignlabs.com/)  
Vérification d'utilisation de DoH: [cloudflare-dns.com](https://cloudflare-dns.com/help) ou [Browsing Experience Security Check](https://www.cloudflare.com/en-gb/ssl/encrypted-sni/#results)  
Outil de vérification de configuration d'un tas de services: [mxtoolbox](https://mxtoolbox.com/SuperTool.aspx)  

# Risques résiduels  
Il y à plusieurs situation que nous ne pouvons pas contrer ou prévoir :  

* Vulnérabilités logicielles :  
Les vulnérabilités dans les logiciels utilisés pour se protéger peuvent également être exploitées par des attaquants pour compromettre la sécurité du système DNS.

* Erreurs de configuration :  
Si des solutions de contre-mesures sont mal configurées, cela peut entraîner des vulnérabilités qui pourraient être exploitées par des attaquants.

* Panne physique ou de connexion internet :  
Nous n'avons pas de redondance par manque de moyen. Le service DNS hébergé sur une machine physique qui tomberait en panne serait impacté avec pour conséquence une indisponibilité.

# Assurer la maintenance   
* Mise à jour régulière des services DNS
* Vérification régulier du cache du résolveur

# Sources  

[1] Analyse des menaces pour le système des noms de domaine (DNS), https://datatracker.ietf.org/doc/rfc3833/, consulté le 07/05/2023  
[2] Wikipédia section 'sécurité du DNS', https://fr.wikipedia.org/wiki/Domain_Name_System#S%C3%A9curit%C3%A9_du_DNS, consulté le 07/05/2023  
[3] Point 4. du cours d'administration système et réseau II de V.Van den schriek, https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76291, 
    consulté le 08/05/2023  
[4] Wikipédia définition d'une attaque 'man in the middle', https://fr.wikipedia.org/wiki/Attaque_de_l%27homme_du_milieu, consulté le 08/05/2023  
[5] Le DNS Spoofing : Comment ça marche et comment se protéger?, https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml, consulté le 08/05/2023  
[6] Article Wikipédia sur les attaques par déni de service, https://fr.wikipedia.org/wiki/Attaque_par_d%C3%A9ni_de_service, consulté le 08/05/2023  
[7] Qu'est-ce que le tunneling DNS ?, https://www.paloaltonetworks.com/cyberpedia/what-is-dns-tunneling, consulté le 08/05/2023  
[8] Article Wikipédia sur le Domain Name System Security Extensions (DNSSEC), https://fr.wikipedia.org/wiki/Domain_Name_System_Security_Extensions, consulté le 08/05/2023  
[9] L'explication du chiffrement des DNS, https://blog.cloudflare.com/fr-fr/dns-encryption-explained-fr-fr/, consulté le 22/05/23  