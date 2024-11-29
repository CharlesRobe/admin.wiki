# Identification du problème
Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  
On arrive pas à accéder à l'intranet.

![Capture d'écran 2024-11-29 014627](https://github.com/user-attachments/assets/d344ba56-ed8d-4511-af0a-1059e0d97b0c)

# Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

Dans le résolveur named-checkconf

![Capture d'écran 2024-11-29 015432](https://github.com/user-attachments/assets/11353061-6a8a-4466-9cd4-0b8c5cb4058a)

Il faut changer manuellement mettre un foward pour pas qu'il hérite.


Sauf que ça ne suffit pas et le problème vient d'autre pars car le résolveur est bien configurer, ont peux donc analyser la tram wireshark entre le 
résolveur et le switch pour voir ce qui se passe.

![Capture d'écran 2024-11-29 021409](https://github.com/user-attachments/assets/60bc3ae7-d38e-4597-a0e4-e064bb9409a4)

On voit que le résolveur (192.168.0.2) reçoit une erreur, port inaccessible, quand il essaye de joindre le soa. Le named.conf est probablement mal configuré car c'est lui qui rend les port accessible ou non.

# Description du problème 
Où se trouve l'erreur?   
La première dans la zone 0.168.192.in-addr.arpa du named.conf du résolveur. 
Et la deuxième dans le listen-on des options du named.conf soa 
Quel est le lien entre les symptômes et cette erreur? 
Pour la première ça empêchait la résolution dns inverse car ça renvoyait au mauvaise endroit

Pour la deuxième c'est le port d'écoute qui était sur le 127.0.0.1 sauf que la requête vient du résolveur sur 192.168.0.2 donc il n'acceptait pas la requête  
# Proposition de solution 
Que faire pour régler le problème? 
Pour le premier rajouer Forward only; dans la zone  0.168.192.in-addr.arpa du named.conf du résolveur. 
Pour le deuxieme mettre le listen sur 192.168.0.2 au lieu de 127.0.0.1
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 
Pour le premier faire un dig -x 192.168.0.4

![Capture d'écran 2024-11-29 030255](https://github.com/user-attachments/assets/2a15c907-a8c6-40b7-8aaf-36c76467b339)


Pour le deuxième ping l'intranet (et google pour être sur que ça fonctionne toujours)

![Capture d'écran 2024-11-29 030416](https://github.com/user-attachments/assets/89744586-6433-4916-8494-b7f03ca13674)

