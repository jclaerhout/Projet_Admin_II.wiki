Justin Hespel Louis 2TL2-3

***

# Biens à protéger

* Les données stockées sur le VPS (Base de données, informations personnelles des clients ou les données sensibles de l'entreprise).
* Les services exécutés sur le VPS.
* L'accès au VPS lui-même, qui doit être protégé contre les accès non autorisés.

# Vulnérabilités/Menaces

Panne de l'infrastructure du fournisseur
Perte de données
Attaques DDoS
Accès non autorisé
Malware
Vulnérabilités logicielles
Erreur humaine




# Risques

| Menaces | Probabilité | Impact | Estimation du risque | Contre-mesures |
| ------- | ---------- | ------------- | ------------------- | ------------- |
| Panne de l'infrastructure du fournisseur | Moyen <br> 99,5% SLA [1] (43h et 48min down/an) | Fort | Moyen | - Utiliser plusieurs instances de VM <br> 99,99% SLA [1] (53min down/an) |
Perte de données | Moyen | Fort | Elevé | - Backups sur un autre datacenter
| Attaques DDoS | Élevée | Fort | Élevé | - Utiliser le service anti DDoS compris dans l'offre Google Compute Engine |
|Accès non autorisé | Moyen | Fort | Elevé | - Mots de passe forts <br> - Authentification à deux facteurs <br> ((Ne pas donner des droits trop important aux employés))(éviter attaque interne) |
| Malware | Moyenne | Fort | Élevé | - Logiciels antivirus <br> - Scan régulier du VPS |
| Vulnérabilités logicielles | Moyenne | Fort | Élevé | - Appliquer régulièrement les correctifs de sécurité |
| Erreur humaine | Moyenne | Fort | Moyenne | - Mettre en place des processus de vérification et de validation <br> - Former le personnel |


# Classement des menaces en fonction du risque

# Contre-mesures

# Risques résiduels

oskour
Erreur humaine:
Protection du mot de passe d'un utilisateur reste sa responsabilité donc s'il se prend un virus sur sa machine et qu'il se fait voler ses identifiants on ne peux pas faire grand chose contre ça
Former le personnel

# Plan de maintenance

# Bibliographie

[1] Google Compute Engine SLA [https://cloud.google.com/compute/sla](https://cloud.google.com/compute/sla), consulté le 06/05/2023