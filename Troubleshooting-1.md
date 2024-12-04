NOM : ROBERT |
Prénom : Charles |
Classe : 2TL1 |
Date : 29/11/2024

# Identification du problème

Après avoir lancé la simulation j'ai voulu vérifié si le pc avait accès a internet en ping 8.8.8.8 et ça fonctionne. J'essaye de voir si le client peux ping www.google.com ou www.woodytoys.lab et ça ne fonctionne pas, erreur : "Temporary failure in name résolution".



![Capture d'écran 2024-12-04 114239](https://github.com/user-attachments/assets/c15475fa-8124-4028-9c59-7f27649a34d4)




# Collecte des symptômes


Je décides de faire un dig depuis le client  pour avoir plus d'info: dig @192.168.0.2 www.google.com.

![Capture d'écran 2024-11-29 012527](https://github.com/user-attachments/assets/bb4f83bb-0eb6-4f5d-a930-1fab704d1854)

Je vois un "recursion requested but not available" donc le named.conf du resolveur est surement mal configuré.
Je décide quand même d'aller voir les logs du resolveur (avec named -g) pour confirmer mon diagnostic.
![Capture d'écran 2024-12-04 120201](https://github.com/user-attachments/assets/c347e0bd-045c-4a1c-9c52-660071d081cf)

Et le message d'erreur "allow-query-cache did not match" est affiché. Je suis sur maintenant que le problèeme est dans les options du named.conf du résolveur.



# Description du problème 
## Où se trouve l'erreur?   
Dans le named.conf du résolveur dans le allow-recursion dans les options. 
![Capture d'écran 2024-12-04 121728](https://github.com/user-attachments/assets/eac49323-20a5-4f83-921f-3cc8bf94d3f5)

## Quel est le lien entre les symptômes et cette erreur? 
La récursion était configurée pour être autorisée sur le 192.168.1.0/24, mais le réseau utilisé est le 192.168.0.0/24. Du coup, le résolveur bloquait les requêtes DNS venant de notre réseau, ce qui empêche la résolution des noms de domaine comme www.google.com ou www.woodytoys.lab.
# Proposition de solution 
## Que faire pour régler le problème? 
Il faut changer le 192.168.1.0 en 192.168.0.0 dans le allow-reccursion des options du named.conf.
![Capture d'écran 2024-12-04 122337](https://github.com/user-attachments/assets/8a6cd456-2db1-4456-be95-9404fe5ac5fb)

## Comment valider que le problème est effectivement résolu?
 ### Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 
=nous pouvons refaire les pings qui ne fonctionnait pas à la base.

![Capture d'écran 2024-11-29 013730](https://github.com/user-attachments/assets/8dd8d885-772c-4945-9f8f-d7abb0a8f94e)

Ils fonctionnent, on peut aussi refaire le dig @192.168.0.2 www.woodytoys.lab.

![Capture d'écran 2024-11-29 013900](https://github.com/user-attachments/assets/b99d28e6-3078-4206-abdb-50cd04f56d72)

Il fonctionne aussi, problème réglé.