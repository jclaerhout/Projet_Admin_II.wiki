# Identification du problème   
Le réseau est implémenter sur google cloud platform. GCP bloque certains ports et possède une documentation sur les différentes règles de firewall(https://cloud.google.com/firewall/docs/using-firewalls). Malgré les règles de firewall respecté et une configuration qui a l'air correcte ce blocage a persisté avec d'autres ports ce qui a causé beaucoup de problème lors de l'implémentation publique.

# Partie fonctionnel   
## La résolution DNS est correcte et fonctionnelle.
- Voici un ping depuis un client du réseau : 
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/f0ff99af-9d3f-41ae-b237-04ca1b0dcd38)      

- Voici un ping de mon ordinateur personnel vers `mail.l2-3.ephec-ti.be` :   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/353b6004-81fb-4960-846c-6ac77c12f090)   
Le problème ne vient donc pas de cette partie du DNS, et le A record est donc correct comme vérifier avec https://dnschecker.org/        
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/a9d76da1-d5f6-412a-abe0-92074722b2e3)

# Problèmes rencontrer   
- Voici un nmap effectué depuis mon ordinateur personnel afin de voir les ports accessibles de l'extérieur :   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/6f5b5b04-6907-450e-9669-14ef44457e61)   
Ce nmap montre que les ports liés au mail. Pour contourner ce problème, j'ai cherché des alternatives en utilisant d'autres ports (notamment 465/587/2525) et en essayant de contourner les ports potentiellement problématiques avec GCP. À partir de là, plusieurs possibilités pourraient être la cause du problème.

## Possibilité de problèmes :         
- 1 : Le serveur SMTP lui-même refuse la connexion avec notre réseau et l'extérieur, bien que cela semble peu probable compte tenu des commentaires d'autres utilisateurs sur Internet.   
- 2 : Un problème avec GCP au niveau des ports utilisés pour les services de messagerie. Cette option est également très peu probable, car je serais l'un des seuls à rencontrer ce problème après avoir effectué de nombreuses recherches sur Internet pour trouver d'autres utilisateurs dans la même situation.   
- 3 : Un problème de configuration dans l'un des fichiers liés au mail dans le réseau. Il s'agit de l'option la plus probable, mais problématique, car le problème n'est pas signalé dans les logs. 

# Trouver le problème   
- Tout d'abord, vérifier si les ports sont correctement exposés à partir du serveur de messagerie, ce qui semble être le cas.
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/7a3c428d-a304-49d1-9f14-3e1475b23cbd)   

- Ensuite essayer avec un `netstat -nltpu`   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/136e1150-1221-4134-8578-4d78e3ac39c5)   
Les ports sont donc bien indiqué dans la configuration étant donné qu'il apparaissent correctement avec ces deux commandes.   

- J'ai pensé à envoyer un e-mail depuis Outlook vers l'un des utilisateurs du réseau, car je sais qu'Outlook peut parfois fournir des indications sur l'échec de l'envoi d'un e-mail. Cependant, cela n'a pas été concluant et les pistes n'ont mené à rien.      
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/3aed81dc-cab6-486a-93fd-f63e0c467474)   

- Après la mise en place du courrier électronique en public, le blocage des ports a entraîné des connexions refusées dans de nombreux échanges/tests qui fonctionnaient auparavant, tels que la connexion à Mutt ou l'envoi de messages via Mutt. Cette erreur se produit systématiquement maintenant.      
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/15c070e7-1a0e-4cfc-92f0-f78ba62a3d2f)   

- Les tentatives classiques avec Telnet ne fonctionnent plus non plus.      
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/1fd19de4-3306-4eed-833d-304db081e013)   

- Test d'une connexion avec client ssl.   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/aa70d47f-3197-4403-a330-45f72f2bf580)      

# Conclusion   
Je n'ai pas réussi à résoudre cette erreur. L'erreur semble provenir de la configuration d'un des fichiers liés à la configuration du mail.

J'aurais potentiellement dû revenir à une ancienne version du serveur de messagerie interne lorsque le courrier fonctionnait avant sa mise en place publique, mais je n'y ai pas pensé suffisamment rapidement.

# Mise en place de la sécurité du réseau dans un cadre fonctionnel 
J'ai toutefois essayé de mettre en place une sécurité DKIM fonctionnelle, même si je ne peux pas la vérifier et la tester en pratique. Cette sécurité est mentionnée dans la documentation du mail.
