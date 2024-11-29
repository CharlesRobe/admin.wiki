NOM : ROBERT |
Prénom : Charles |
Classe : 2TL1 |
Date : 29/11/2024

# Identification du problème

Le client n'arrive à accéder ni aux sites internet ni à l'intranet (www.google.com, www.woodytoys.lab,...) via leur nom.



![Capture d'écran 2024-11-29 012108](https://github.com/user-attachments/assets/6852445a-b69e-42e7-a5fe-3fed63912839)



# Collecte des symptômes


On peut faire un dig depuis le client  : dig @192.168.0.2 www.woodytoys.lab.

![Capture d'écran 2024-11-29 012527](https://github.com/user-attachments/assets/bb4f83bb-0eb6-4f5d-a930-1fab704d1854)

On voit un "recursion requested but not available" donc le named.conf du resolveur est surement mal configuré.




# Description du problème 
## Où se trouve l'erreur?   
Dans le named.conf du résolveur dans le allow-recursion dans les options. 
## Quel est le lien entre les symptômes et cette erreur? 
La récursion était autorisée sur le 192.168.1.0/24 or on est sur le 192.168.0.0/24. Le résolveur ne pouvait donc pas interroger les serveurs .
# Proposition de solution 
## Que faire pour régler le problème? 
Il faut changer le 192.168.1.0 en 192.168.0.0.
## Comment valider que le problème est effectivement résolu?
 ### Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 
Refaire les ping qui ne fonctionnait pas.

![Capture d'écran 2024-11-29 013730](https://github.com/user-attachments/assets/8dd8d885-772c-4945-9f8f-d7abb0a8f94e)

On peut aussi refaire le dig @192.168.0.2 www.woodytoys.lab.

![Capture d'écran 2024-11-29 013900](https://github.com/user-attachments/assets/b99d28e6-3078-4206-abdb-50cd04f56d72)

