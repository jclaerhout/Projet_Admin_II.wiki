# Menaces et risques associés[1][2]

## Connexion au serveur   
Notre système de courrier électronique est géré via les services Postfix et Dovecot. Cependant, l'utilisation d'un MTA tel que Postfix présente une vulnérabilité importante. Pour éviter les utilisations malveillantes du nom de domaine de notre entreprise, nous recommandons de configurer un MSA qui exige une authentification pour envoyer des e-mails. Cette mesure de sécurité permettra de protéger l'accès au MTA et de prévenir les utilisations malveillantes du nom de domaine de notre entreprise.   

## Gain d'accès aux mails   
Lors de l'utilisation de protocoles de messagerie tels que SMTP, POP3 et IMAP, les informations sont transmises en clair, ce qui peut entraîner une interception de la communication et la lecture des données échangées. Pour garantir la confidentialité des données, il est nécessaire de chiffrer la communication à l'aide du protocole TLS. Toutefois, il est recommandé d'utiliser une solution de chiffrement de bout en bout, comme S/MIME ou PGP, pour assurer une protection totale des données pendant la transmission du message.   

## Les Spams   
Il est crucial que les e-mails de l'entreprise ne soient pas considérés comme du spam pour garantir leur arrivée dans la boîte de réception du destinataire. Pour réussir cela, les filtres anti-spam doivent être passés. Pour cela, l'adresse IP doit être sur la white-lists DNS et non sur la black-lists DNS, un RR de type PTR doit être enregistré dans le serveur DNS et des mécanismes de protection contre le spoofing tels que SPF et DKIM ou spamassassin doivent être utilisés.   

## Stockages des mails   
Le serveur de messagerie est conteneurisé et hébergé sur Google Cloud Platform pour permettre une utilisation légère et une grande portabilité. Cependant, il est essentiel de sauvegarder les e-mails de manière permanente et sécurisée. Les volumes sont une solution pour enregistrer tous les fichiers d'un dossier en particulier. Ainsi, pour garantir la conservation de tous les e-mails, il est nécessaire de mettre en place un volume sur l'hébergement cloud utilisé.

## Spoofing   
Il est possible pour une personne malveillante d'usurper l'identité de l'entreprise en utilisant son nom de domaine pour envoyer des e-mails. Pour minimiser ce risque, des solutions comme SPF et DKIM peuvent être mises en place. SPF permet d'authentifier les adresses IP autorisées pour envoyer des e-mails avec le nom de domaine de l'entreprise, tandis que DKIM signe numériquement les e-mails pour garantir leur authenticité.   

# Contre-mesures possible[3]   
## Connexion au serveur      
* Ajout d'un pare-feu   
Cela permet d'avoir une barrière de sécurité entre le serveur mail et Internet. Il examine et filtre le trafic entrant, permettant ainsi de bloquer les connexions provenant d'adresses IP suspectes ou non autorisées. Cela empêche les personnes non autorisées d'accéder directement au serveur mail.  
## Gain d'accès aux mails   
* Implémentation de TLS      
L'implémentaion de TLS sur un serveur de messagerie sécurise les communications en chiffrant les données lors de leur transit, garantissant ainsi la confidentialité et l'intégrité des emails échangés, ce qui renforce la protection contre l'interception et la manipulation des messages.   
## Les Spams   
* Ajout de Spamassassin   
Cela permet l'ajout d'une whitelist et d'une blacklist ce qui permet d'empêcher les spams d'atteindre une boîte mail en contrôlant les expéditeurs autorisés ou bloqués. Spamassassin utilise aussi un ensemble de règles et de critères prédéfinis pour évaluer les e-mails entrants comme l'analyse du contenu, la vérification des en-têtes, la détection de caractéristiques des spams connus et bien d'autres.   
## Stockages des mails   
* Ajout d'un volume   
Cela permet de séparer les données sensibles, telles que les emails envoyés, du reste de l'infrastructure. Cela renforce la sécurité en réduisant les points d'accès potentiels aux données sensibles. Par exemple, si le serveur de messagerie est compromis, les données stockées dans le volume peuvent être mieux protégées, car elles sont isolées du reste du système.   
## Spoofing   
* Ajout de DKIM    
Les e-mails sont authentifiés et vérifiés, ce qui permet de protéger contre le spoofing et de renforcer la confiance dans les communications par e-mail. Les destinataires peuvent s'assurer de l'origine légitime des e-mails en vérifiant la signature DKIM. Ce qui permet de limiter les risques de fraude, de phishing et d'autres attaques basées sur l'usurpation d'identité. 

# Contre-mesures       
- Pour la sécurisation de notre serveur mail, nous avons décidé de le positionner en DMZ. Cela permet une meilleur communication avec l'extérieur tout en protégeant le réseau interne de menaces pouvant provenir de mail depuis l'extérieur.   

- L'utilisation de TLS pour renforcer la sécurité des messages en chiffrant les connexions et en prévenant l'interception des emails. La configuration adéquate avec TLS assure la confidentialité des communications, protégeant ainsi les informations sensibles contre les attaques potentielles.   

- Utiliser DKIM pour la signature de nos mails afin qu'aucune usurpation d'identité ne sois possible.        

## Connexion au serveur   
  
## Gain d'accès aux mails   
   
## Les Spams   
  
## Stockages des mails   

## Spoofing      

# Contre-mesures possible[3]   
## Connexion au serveur      
* Ajout d'un pare-feu   
Cela permet d'avoir une barrière de sécurité entre le serveur mail et Internet. Il examine et filtre le trafic entrant, permettant ainsi de bloquer les connexions provenant d'adresses IP suspectes ou non autorisées. Cela empêche les personnes non autorisées d'accéder directement au serveur mail.   
## Gain d'accès aux mails   
* Ajout de S/MIME   
Cela permet de protéger l'accès aux mails de personnes non autorisées en cryptant les messages, en authentifiant les expéditeurs, en garantissant l'intégrité des messages et en offrant une protection contre les attaques d'interception. Ces fonctionnalités renforcent la confidentialité, l'authenticité et l'intégrité des communications   
## Les Spams   
* Ajout de Spamassassin   
Cela permet l'ajout d'une whitelist et d'une blacklist ce qui permet d'empêcher les spams d'atteindre une boîte mail en contrôlant les expéditeurs autorisés ou bloqués. Spamassassin utilise aussi un ensemble de règles et de critères prédéfinis pour évaluer les e-mails entrants comme l'analyse du contenu, la vérification des en-têtes, la détection de caractéristiques des spams connus et bien d'autres.  

- Utiliser DMARC renforce la sécurité d'un serveur de messagerie en authentifiant les emails sortants, réduisant ainsi le risque de spam, de phishing et d'usurpation d'identité, tout en fournissant des rapports détaillés sur la délivrabilité des emails.

# Tableau récapitulatif   
| Menaces                                            | Probabilité | Impact | Estimation du risque | Contre-mesures                                                                                                                                      |
|----------------------------------------------------|-------------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Connexion au serveur                         | Élevé       | Élevé         | Élevé          |  Ajout d'un pare-feu                                    |
| Gain d'accès aux mails                       | Moyenne     | Moyen à élevé | Élevé          |  Mise en place de S/MIME ou PGP / TLS                   |
| Les Spams                                    | Moyenne     | Moyen         | Moyen          |  Ajout d'une white/black-list pour trier les arrivées   |                
| Stockages des mails                          | Faible      | Élevé         | Élevé          |  Mise en place d'un volume servant à stocker les e-mails|   
| Spoofing                                     | Moyenne     | Moyen         | Élevé          |  Utilisation de SPF/DKIM                                |

# Risques résiduels
* Gain d'accès aux mails
    - Mettre en place S/MIME ou PGP serait le plus efficace mais leurs implémentain n'est pas nécessaire dans le cadre du projet. TLS sera suffisant pour protéger l'accès aux mails dans notre cas   
* Les Spams   
    - La mise en place de Spamassassin serait idéal pour protéger le réseaux d'email non désiré. Mais cela n'est pas nécessaire dans le cadre de notre projet.   

# Plan de maintenance   
1. Mises à jour régulières des différents services.   
2. Regarder les logs du serveur régulièrement.   
3. Regarder les logs du pare-feu.   
4. Vérification du bon fonctionnement des différents services de protection.


# Bibliographie   
[1] Wikipedia TCP (https://fr.wikipedia.org/wiki/Transport_Layer_Security), Date de consultation : 12/05/2023   
[2] Virginie Van Den Schrieck  (https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=77107), Date de consultation : 12/05/2023   
[3] Wikipedia MSA (https://en.wikipedia.org/wiki/Message_submission_agent), Date de consultation : 22/05/2023   