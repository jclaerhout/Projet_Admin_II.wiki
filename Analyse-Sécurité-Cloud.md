Justin Hespel Louis 2TL2-3

***

# Biens à protéger

* Les données stockées sur le VPS (Base de données, informations personnelles des clients, données sensibles de l'entreprise, ...).
* Les services exécutés sur le VPS.
* L'accès au VPS lui-même, qui doit être protégé contre les accès non autorisés.

<br>

# Menaces et Risques associés[1][2]

### Panne de l'infrastructure du fournisseur
* Une panne des services du fournisseur peut coûter beaucoup d'argent à l'entreprise. En effet, si le fournisseur du VPS cloud rencontre des problèmes avec son infrastructure,
cela peut entraîner l'interruption des services de l'entreprise. 
Cela peut affecter la productivité, les revenus ainsi que la réputation de l'entreprise par une dégradation de l'image de marque et le mécontentement des clients.

### Perte de données
* Une perte de données peut survenir en cas de défaillance du système de stockage ou de sauvegarde, de dysfonctionnement du matériel ou d'erreur humaine. 
Cela peut causer des dommages irréparables aux données de l'entreprise, tels que la perte de clients, de transactions ou de données critiques.


### Attaques DDoS
 * Les attaques par déni de service distribué (DDoS) peuvent rendre les services d'hébergement VPS cloud indisponibles en submergeant le réseau de trafic illégitime. 
Les attaquants peuvent viser les services hébergés sur le VPS, ce qui peut entraîner une perte de chiffre d'affaires et une atteinte à la réputation de l'entreprise.


### Accès non autorisé
* L'accès non autorisé peut se produire lorsque des personnes non autorisées ont accès aux identifiants et mots de passe de l'utilisateur. 
Cela peut permettre à des tiers malveillants de prendre le contrôle du VPS et d'y installer des logiciels malveillants ou de voler des données sensibles.


### Malware
* Les logiciels malveillants peuvent infecter les VPS cloud, entraînant la perte de données et la corruption du système.   
Les logiciels malveillants peuvent également être utilisés pour prendre le contrôle du VPS et effectuer des attaques contre d'autres systèmes.


### Vulnérabilités logicielles
* Les vulnérabilités logicielles peuvent être exploitées par des tiers malveillants pour accéder au VPS et y installer des logiciels malveillants, 
voler des données ou effectuer d'autres actions malveillantes. Les vulnérabilités peuvent résulter d'un code mal écrit ou d'un manque de mise à jour du logiciel.


### Erreur humaine
* Les erreurs humaines peuvent inclure la configuration incorrecte du VPS, 
l'installation de logiciels malveillants par inadvertance ou la suppression accidentelle de données importantes.


### Destruction/disparition de serveurs du fournisseur
* En cas de catastrophe naturelle, d'incendie ou d'autres événements imprévus, les serveurs hébergeant les VPS cloud peuvent être détruits ou perdus. 
Cela peut entraîner l'indisponibilité des services et une perte de l'entièreté des données du VPS.

<br>

# Classement des menaces en fonction du risque

 1. Accès non autorisé
 2. Perte de données
 3. Vulnérabilités logicielles
 4. Malware
 5. Erreur humaine
 6. Attaques DDoS
 7. Panne de l'infrastructure du fournisseur
 8. Destruction/disparition de serveurs du fournisseur

<br>

# Contre-mesures

### 1. Accès non autorisé
* Authentification par échange de clés SSH
  - Le système de de clés et de transfert de clés SSH est déjà implémenté automatiquement chez l'hébergeur choisit.
* Mise en place d'un pare-feu.
* Mise en place de mots de passe forts pour les comptes des utilisateurs du VPS.  
  - Les mots de passe fort permettent d'éviter les attaques par force brute.
  - Mots de passe de 12 caractères minimum avec caractères spéciaux.
* Mise en place de la double authentification pour les comptes des utilisateurs du VPS.  
  - La mise en place de la double authentification permet de grandement réduire les chances d'avoir un compte compromis.
* Donner les droits d'accès minimum aux employés dans la liste des rôles 
  - Donner les droits d'accès minimum permet d'éviter que les employés puissent faire des actions qu'ils ne sont pas censés faire. Et si leurs compte est compromis les dégâts seront limités.

### 2. Perte de données
* Mise en place de Backups[5]. 
  - Utilisation de l'API "Backup and DR" de Google[6].

### 3. Vulnérabilités logicielles
* Appliquer régulièrement les correctifs de sécurité pour corriger les failles de sécurité connues.
* Vérifier que les logiciels/images utilisées ne possèdent pas de failles connues.

### 4. Malware
* Mise en place d'un pare-feu pour bloquer les attaques de malwares.
* Mise en place de logiciels antivirus pour détecter et supprimer les malwares 
  - Utilisation de ClamAV qui est un antivirus open source fort réputé. [8] 
  - Installation de ClamAV voir [How to Install and Use ClamAV on Ubuntu](https://linuxhint.com/install_clamav_ubuntu/)[9].
* Scanner régulièrement le VPS pour détecter les malwares.

### 5. Erreur humaine
* Former le personnel pour éviter les erreurs humaines.
* Mise en place de procédures internes à l'entreprise pour encadrer les actions des employés.
* Mettre en place des processus de vérification et de validation pour détecter les erreurs avant qu'elles ne causent des problèmes.

### 6. Attaques DDoS
* Utiliser un service anti-DDoS  
  - Utilisation de Google Cloud Armor (inclus dans l'offre Google Compute Engine)[7].

### 7. Panne de l'infrastructure du fournisseur
* Utiliser plusieurs instances de VM[4] pour passer de 99,5% SLA[3] (43 heures et 48min down/an) à 99,99% SLA[3] (53min down/an).

### 8. Destruction/disparition de serveurs du fournisseur
* Mise en place de Backups dans un autre datacenter pour éviter la perte totale des données en cas d'incident majeur   
  - Utilisation de l'API "Backup and DR" de Google[6].


<br>
<br>

| Menaces                                            | Probabilité | Impact | Estimation du risque | Contre-mesures                                                                                                                                      |
|----------------------------------------------------|-------------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Panne de l'infrastructure du fournisseur           | Moyenne     | Fort   | Élevé                | - Utiliser plusieurs instances de VM                                                                                                                |
| Perte de données                                   | Élevée      | Fort   | Élevé                | - Backups sur un autre datacenter                                                                                                                   |
| Attaques DDoS                                      | Moyenne     | Fort   | Élevé                | - Utiliser le service anti DDoS compris dans l'offre Google Compute Engine                                                                          |
| Accès non autorisé                                 | Élevée      | Fort   | Élevé                | - Mots de passe forts <br> - Authentification à deux facteurs <br> - Authentification par échange de clés SSH |
| Malware                                            | Moyenne     | Fort   | Élevé                | - Logiciels antivirus <br> - Scan régulier du VPS                                                                                                   |
| Vulnérabilités logicielles                         | Élevée      | Fort   | Élevé                | - Appliquer régulièrement les correctifs de sécurité                                                                                                |
| Erreur humaine                                     | Moyenne     | Fort   | Moyen                | - Mettre en place des processus de vérification et de validation <br> - Former le personnel                                                         |
| Destruction/disparition de serveurs du fournisseur | Faible      | Fort   | Moyen                | - Backups sur un autre datacenter                                                                                                                   |

<br>

# Risques résiduels


* Panne de l'infrastructure du fournisseur
    - Utiliser plusieurs instances de VM coute trop d'argent pour être mis en place lors de notre projet
* Perte de données  
    - Backups difficiles à mettre en place dans le cadre de notre projet.
* Erreur Humaine :   
    - Il s'agit d'un travail à mettre en œuvre au niveau de l'entreprise.
* Destruction/disparition de serveurs du fournisseur  
    - Backups difficiles à mettre en place dans le cadre de notre projet.

<br>

# Plan de maintenance

1. Changement régulier de mot de passes
2. Mise à jour des services
3. Scan régulier du VPS
4. Vérification de la liste des employées possédant des droits sur le VPS
5. Vérification du fonctionnement des backups
6. Vérification des règles du pare-feu

<br>

# Bibliographie

Source principale : Cours Administration système et réseaux II 2023 de Mme V. Van den Schrieck et M. J. Noel

[1] Les six principales vulnérabilités du Cloud [https://www.crowdstrike.fr/cybersecurity-101/cloud-security/cloud-vulnerabilities/](https://www.crowdstrike.fr/cybersecurity-101/cloud-security/cloud-vulnerabilities/), consulté le 06/05/2023

[2] Risques, menaces et défis liés à la sécurité du Cloud [https://www.crowdstrike.fr/cybersecurity-101/cloud-security/cloud-security-risks-threats-challenges/](https://www.crowdstrike.fr/cybersecurity-101/cloud-security/cloud-security-risks-threats-challenges/), consulté le 06/05/2023

[3] Google Compute Engine SLA [https://cloud.google.com/compute/sla](https://cloud.google.com/compute/sla), consulté le 06/05/2023

[4] Groupes d'instances GCE [https://cloud.google.com/compute/docs/instance-groups?hl=fr#autoscaling](https://cloud.google.com/compute/docs/instance-groups?hl=fr#autoscaling), consulté le 05/05/2023

[5] Get started with Backup and DR: protect and recover a Compute Engine instance [https://cloud.google.com/backup-disaster-recovery/docs/quickstarts/gce-instances-backup-recovery](https://cloud.google.com/backup-disaster-recovery/docs/quickstarts/gce-instances-backup-recovery), consulté le 06/05/2023

[6] Backup and DR Service API [https://cloud.google.com/backup-disaster-recovery](https://cloud.google.com/backup-disaster-recovery), consulté le 06/05/2023

[7] Google Cloud Armor [https://cloud.google.com/armor](https://cloud.google.com/armor), consulté le 06/05/2023

[8] ClamAV [https://www.clamav.net/](https://www.clamav.net/), consulté le 06/05/2023

[9] How to Install and Use ClamAV on Ubuntu [https://linuxhint.com/install_clamav_ubuntu/](https://linuxhint.com/install_clamav_ubuntu/), consulté le 06/05/2023
