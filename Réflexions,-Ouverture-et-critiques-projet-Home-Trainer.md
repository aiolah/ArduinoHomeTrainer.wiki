# Comment votre montage peut-il s'intégrer dans le projet plus global de Home Trainer ? Dans quelle mesure devra-t-il être adapté ?
Notre montage s'intègre dans le projet global de Home Trainer pour de la rééducation des cyclistes qui ont subit un accident à vélo. il faudra adapter le notre montage pour : 
* La fixation du capteur de pouls car la mesure n'est pas assez précise si le capteur n'est pas bien fixé sur le doigts du patient, il faut donc trouver un moyen de bien fixer le capteur de pouls au doigt du patient lors de la mesure. 
* Trouver un moyenne d'ajouter de la résistance sur le Home Trainer pour que l'effort du patient soit plus intense

# Ouverture : réflexion sur les futures améliorations possibles et les défis à relever.
* Analyse des avantages et des inconvénients des capteurs utilisés.
* Envoi de l’horodatage directement depuis l’Arduino via un message MQTT, au lieu de le générer dans Node-RED avec un nœud Inject, afin d’améliorer la cohérence temporelle des données.

* Suppression de l’horodatage côté Node-RED pour simplifier le flux de traitement.

* Utilisation de WebSockets pour l’affichage des données en temps réel sur une interface web.

* Développement ou intégration d’interfaces alternatives à celles proposées nativement par Node-RED pour améliorer l’ergonomie et la flexibilité du système.

# Critique : qu'est-ce qui aurait pu être fait autrement, quelles sont les limites du système, etc ?
* L'utilisation d'autres capteurs comme le lecteur de carte RFID pour créer des profils avec des 