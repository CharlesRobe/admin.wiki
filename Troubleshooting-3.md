# Identification du problème
Impossible d'accéder à l'intranet

# Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 
Wireshark sur le connexion entre le switch et le résolveur.

![Capture d'écran 2024-11-29 132505](https://github.com/user-attachments/assets/b8dbcf95-7c62-486e-979e-f534d4c0e806)

On voit que quand le client arrive à contacter le résolveur mais que celui ci répond directement qu'il n'a rien qui correspond à ce nom

# Description du problème 
Où se trouve l'erreur?   
Dans le named.conf du résolveur.
Quel est le lien entre les symptômes et cette erreur? 
Comme la zone n'était pas configurer, rien n'indiquait au résolveur comment résoudre la requête.
# Proposition de solution 
Que faire pour régler le problème? 

Rajouter la configuration pour la zone comme ça le résolveur peut demander les bonnes adresse au soa pour ensuite les donner au client quand il en voudra une.

Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu.

Refaire le ping qui ne fonctionnait pas et ping google pour être sur que ça fonctionne toujours 

 
![Capture d'écran 2024-11-29 133911](https://github.com/user-attachments/assets/6b47c76d-c9eb-4fd8-ba60-1fd4c1133289)
