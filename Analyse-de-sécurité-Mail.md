# Bien à protéger[1][2]

## Connexion au serveur   
Notre système de courrier électronique est géré via les services Postfix et Dovecot. Cependant, l'utilisation d'un MTA tel que Postfix présente une vulnérabilité importante. Pour éviter les utilisations malveillantes du nom de domaine de notre entreprise, nous recommandons de configurer un MSA qui exige une authentification pour envoyer des e-mails. Cette mesure de sécurité permettra de protéger l'accès au MTA et de prévenir les utilisations malveillantes du nom de domaine de notre entreprise.   

## Gain d'accès aux mails   
Lors de l'utilisation de protocoles de messagerie tels que SMTP, POP3 et IMAP, les informations sont transmises en clair, ce qui peut entraîner une interception de la communication et la lecture des données échangées. Pour garantir la confidentialité des données, il est nécessaire de chiffrer la communication à l'aide du protocole TLS. Toutefois, il est recommandé d'utiliser une solution de chiffrement de bout en bout, comme S/MIME ou PGP, pour assurer une protection totale des données pendant la transmission du message.   

## Les Spams   
Il est crucial que les e-mails de l'entreprise ne soient pas considérés comme du spam pour garantir leur arrivée dans la boîte de réception du destinataire. Pour réussir cela, les filtres anti-spam doivent être passés. Pour cela, l'adresse IP doit être sur la white-lists DNS et non sur la black-lists DNS, un RR de type PTR doit être enregistré dans le serveur DNS et des mécanismes de protection contre le spoofing tels que SPF et DKIM doivent être utilisés.   

## Stockages des mails   
Le serveur de messagerie est conteneurisé et hébergé sur Google Cloud Platform pour permettre une utilisation légère et une grande portabilité. Cependant, il est essentiel de sauvegarder les e-mails de manière permanente et sécurisée. Les volumes sont une solution pour enregistrer tous les fichiers d'un dossier en particulier. Ainsi, pour garantir la conservation de tous les e-mails, il est nécessaire de mettre en place un volume sur l'hébergement cloud utilisé.

## Spoofing   
Il est possible pour une personne malveillante d'usurper l'identité de l'entreprise en utilisant son nom de domaine pour envoyer des e-mails. Pour minimiser ce risque, des solutions comme SPF et DKIM peuvent être mises en place. SPF permet d'authentifier les adresses IP autorisées pour envoyer des e-mails avec le nom de domaine de l'entreprise, tandis que DKIM signe numériquement les e-mails pour garantir leur authenticité.     

# Tableau récapitulatif   
| Menaces                                            | Probabilité | Impact | Estimation du risque | Contre-mesures                                                                                                                                      |
|----------------------------------------------------|-------------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Connexion au serveur                         | Élevé       | Élevé         | Élevé          |  Configuration d'un MSA                                 |
| Gain d'accès aux mails                       | Moyenne     | Moyen à élevé | Élevé          |  Mise en place de S/MIME ou PGP                         |
| Les Spams                                    | Moyenne     | Moyen         | Moyen          |  Ajout d'une white/black-list pour trier les arrivées   |                
| Stockages des mails                          | Faible      | Élevé         | Élevé          |  Mise en place d'un volume servant à stocker les e-mails|   
| Spoofing                                     | Moyenne     | Moyen         | Élevé          |  Utilisation de SPF/DKIM                                |

# Bibliographie   
[1] Wikipedia (https://fr.wikipedia.org/wiki/Transport_Layer_Security), Date de consultation : 12/05/2023   
[2] Virginie Van Den Schrieck  (https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=77107), Date de consultation : 12/05/2023   