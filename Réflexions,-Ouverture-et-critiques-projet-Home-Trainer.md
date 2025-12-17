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
Nous aurions pu lancer un chronomètre depuis Arduino directement au lieu de passer par Node-Red. De cette façon, c'est le MQTT client qui aurait publié le temps qui passe sur un topic spécifique. Node-Red se serait inscrit à ce topic pour mettre à jour la barre de progression. <br>
L'utilisation d'autres capteurs comme la carte RFID aurait permis davantage de fonctionnalités. Il aurait été intéressant de pouvoir créer des profils pour chaque utilisateur. Les bornes de l'intervalle de la moyenne BPM auraient pu être choisies en fonction du sexe, de l'âge et la forme générale de la personne (plutôt sportive ou non). La personne aurait également pu choisir au préalable ses deux musiques préférées, une en cas de succès et une autre en cas "d'échec". Une session HomeTrainer aurait ainsi pu être davantage personnalisable.