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
Ce nmap montre les ports lié au mail fermé. Pour contourner ce problème j'ai cherché à contourner les ports potentiellement problématiques avec GCP et utiliser d'autres ports(entre autre 465/587/2525). A partir de  ce moment la plusieurs possibilité pourrait en être la cause.   

## Possibilité de problèmes :         
- 1 : SMTP lui-même refuse la connexion avec notre réseau et l'extérieur ce qui me semble peu probable vu les commentaires d'autres utilisateurs sur internet.   
- 2 : Problème avec GCP au niveau des ports servant au services mail. Cette option aussi est très peu probable étant donné que je serais un des seuls à l'avoir après moulte recherche sur internet pour trouver d'autres utilisateurs dans le même cas.   
- 3 : Problème de configuration dans un des fichiers lié au mail dans le réseau. Option la plus probable mais problématique étant donné que le problème n'est pas indiqué dans les logs des services. 

# Trouver le problème   
- Premièrement regardé si les ports sont bien exposé à partir du server mail ce qui est bel et bien le cas.   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/7a3c428d-a304-49d1-9f14-3e1475b23cbd)   

- Ensuite essayer avec un `netstat -nltpu`   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/136e1150-1221-4134-8578-4d78e3ac39c5)   
Les ports sont donc bien indiqué dans la configuration étant donné qu'il apparaissent correctement avec ces deux commandes.   

- J'ai pensé à envoyer un mail depuis Outlook vers un des utilisateurs du réseau car je sais que Outlook peu parfois fournir des pistes quant a l'échec d'envoi d'un mail. Cela n'a pas été concluent à ce niveau la et les pistes ne menait à rien.   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/3aed81dc-cab6-486a-93fd-f63e0c467474)   

- Après l'implémentation mail en publique le blocage des ports m'a mené à recevoir des connexion refusée dans beaucoup d'échanges/test qui fonctionnait auparavant. Comme la connexion à mutt ou encore l'envoi de mail via mutt. Cette erreur apparait maintenant systématiquement.   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/15c070e7-1a0e-4cfc-92f0-f78ba62a3d2f)   

- Essai classique avec telnet qui ne passe plus non plus.   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/1fd19de4-3306-4eed-833d-304db081e013)   

- Test d'une connexion avec client ssl.   
![image](https://github.com/jclaerhout/Projet_Admin_II/assets/115147258/aa70d47f-3197-4403-a330-45f72f2bf580)      

# Conclusion   
Je n'ai pas su trouver comment régler mon erreur. L'erreur proviens sans doute de la configuration d'un de mes fichiers provenant du mail.   
J'aurais aussi potentiellement du revenir à une ancienne version du mail interne quand le mail était fonctionnel avant l'implémentation en publique. Mais je n'y ai pas pensé assez rapidement.

# Mise en place de la sécurité du réseau dans un cadre fonctionnel 
J'ai néanmoins essayer d'implémenter une sécurité DKIM fonctionnelle malgré le fait de ne pas pouvoir la vérifier et tester en pratique.
Cette sécurité est précisé dans la documentation du mail.
