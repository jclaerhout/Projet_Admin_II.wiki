Justin Hespel Louis 2TL2-3

***

# Biens à protéger

* Les données stockées sur le VPS (Base de données, informations personnelles des clients, données sensibles de l'entreprise, ...).
* Les services exécutés sur le VPS.
* L'accès au VPS lui-même, qui doit être protégé contre les accès non autorisés.

# Menaces et Risques associés

### Panne de l'infrastructure du fournisseur
* Une panne des services du fournisseur peut coûter beaucoup d'argent à l'entreprise. En effet, si le fournisseur du VPS cloud rencontre des problèmes avec son infrastructure,
cela peut entraîner l'interruption des services de l'entreprise. 
Cela peut affecter la productivité, les revenus ainsi que la réputation de l'entreprise par une dégradation de l'image de marque et le mécontentement des clients.
* Pour notre hébergement choisi, notre hébergeur promet un 99,5% SLA [1] (43h et 48min down/an) donc il y a probabilité moyenne que cela se produise.

### Perte de données
* Une perte de données peut survenir en cas de défaillance du système de stockage ou de sauvegarde, de dysfonctionnement du matériel ou d'erreur humaine. 
Cela peut causer des dommages irréparables aux données de l'entreprise, tels que la perte de clients, de transactions ou de données critiques.
*

### Attaques DDoS
 * Les attaques par déni de service distribué (DDoS) peuvent rendre les services d'hébergement VPS cloud indisponibles en submergeant le réseau de trafic illégitime. 
Les attaquants peuvent viser les services hébergés sur le VPS, ce qui peut entraîner une perte de chiffre d'affaires et une atteinte à la réputation de l'entreprise.
*

### Accès non autorisé
* L'accès non autorisé peut se produire lorsque des personnes non autorisées ont accès aux identifiants et mots de passe de l'utilisateur. 
Cela peut permettre à des tiers malveillants de prendre le contrôle du VPS et d'y installer des logiciels malveillants ou de voler des données sensibles.
*

### Malware
* Les logiciels malveillants peuvent infecter les VPS cloud, entraînant la perte de données et la corruption du système. 
Les logiciels malveillants peuvent également être utilisés pour prendre le contrôle du VPS et effectuer des attaques contre d'autres systèmes.
*

### Vulnérabilités logicielles
* Les vulnérabilités logicielles peuvent être exploitées par des tiers malveillants pour accéder au VPS et y installer des logiciels malveillants, 
voler des données ou effectuer d'autres actions malveillantes. Les vulnérabilités peuvent résulter d'un code mal écrit ou d'un manque de mise à jour du logiciel.
*

### Erreur humaine
* Les erreurs humaines peuvent inclure la configuration incorrecte du VPS, 
l'installation de logiciels malveillants par inadvertance ou la suppression accidentelle de données importantes.
*

### Destruction/disparition de serveurs du fournisseur
* En cas de catastrophe naturelle, d'incendie ou d'autres événements imprévus, les serveurs hébergeant les VPS cloud peuvent être détruits ou perdus. 
Cela peut entraîner l'indisponibilité des services et une perte de l'entièreté des données du VPS.
*

# Classement des menaces en fonction du risque

#### 1. Accès non autorisé
#### 2. Perte de données
#### 3. Vulnérabilités logicielles
#### 4. Malware
#### 5. Erreur humaine
#### 6. Attaques DDoS
#### 7. Panne de l'infrastructure du fournisseur
#### 8. Destruction/disparition de serveurs du fournisseur



# Contre-mesures

#### 1. Accès non autorisé
* Mise en place d'un pare-feu
* Mise en place de mots de passe forts pour les compte des utilisateur du VPS
* Mise en place de la double authentification pour les compte des utilisateur du VPS
* Donner les droits d'accès minimum aux employés dans la liste des rôles

#### 2. Perte de données
* Mise en place de backups

#### 3. Vulnérabilités logicielles
* Appliquer régulièrement les correctifs de sécurité
* Vérifier que les logiciels/images utilisées ne possèdent pas de failles


#### 4. Malware
* Mise en place d'un pare-feu
* Mise en place de logiciels antivirus 
* Scan régulier du VPS


#### 5. Erreur humaine
* Former le personnel
* Mise en place de procédures internes à l'entreprise
* Mettre ne place des processus de vérification et de validation


#### 6. Attaques DDoS
* Utiliser le service anti DDoS compris dans l'offre Google Compute Engine


#### 7. Panne de l'infrastructure du fournisseur
* Utiliser plusieurs instances de VM[2] pour passer de 99,5% SLA [1] (43h et 48min down/an) à 99,99% SLA [1] (53min down/an)

#### 8. Destruction/disparition de serveurs du fournisseur
* Mise en place de backups chez un autre hébergeur ou autre infrastructure


<br>
<br>

| Menaces                                            | Probabilité | Impact | Estimation du risque | Contre-mesures                                                                                                                                      |
|----------------------------------------------------|-------------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Panne de l'infrastructure du fournisseur           | Moyenne     | Fort   | Élevé                | - Utiliser plusieurs instances de VM                                                                                                                |
| Perte de données                                   | Elevée      | Fort   | Élevé                | - Backups sur un autre datacenter                                                                                                                   |
| Attaques DDoS                                      | Moyenne     | Fort   | Élevé                | - Utiliser le service anti DDoS compris dans l'offre Google Compute Engine                                                                          |
| Accès non autorisé                                 | Elevée      | Fort   | Elevé                | - Mots de passe forts <br> - Authentification à deux facteurs <br> ((Ne pas donner des droits trop important aux employés))(éviter attaque interne) |
| Malware                                            | Moyenne     | Fort   | Élevé                | - Logiciels antivirus <br> - Scan régulier du VPS                                                                                                   |
| Vulnérabilités logicielles                         | Elevée      | Fort   | Élevé                | - Appliquer régulièrement les correctifs de sécurité                                                                                                |
| Erreur humaine                                     | Moyenne     | Fort   | Moyen                | - Mettre en place des processus de vérification et de validation <br> - Former le personnel                                                         |
| Destruction/disparition de serveurs du fournisseur | Faible      | Fort   | Moyen                | - Backups sur un autre datacenter                                                                                                                   |


# Risques résiduels

* Erreur Humaine: 
Quel que soit les formations suivie par le personnel un risque subsiste toujours. Le risque 0 n'est pas atteignable.

# Plan de maintenance

1. Changement régulier de mot de passes
2. Mise à jour des services
3. Scan régulier du VPS
4. Vérification de la liste des employées possédant des droits sur le VPS
5. Vérification du fonctionnement des backups
6. Vérification des règles du pare-feu


# Bibliographie

[1] Google Compute Engine SLA [https://cloud.google.com/compute/sla](https://cloud.google.com/compute/sla), consulté le 06/05/2023

[2] Groupes d'instances GCE [https://cloud.google.com/compute/docs/instance-groups?hl=fr#autoscaling](https://cloud.google.com/compute/docs/instance-groups?hl=fr#autoscaling), consulté le 05/05/2023