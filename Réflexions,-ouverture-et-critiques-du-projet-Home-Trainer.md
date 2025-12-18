# Comment votre montage peut-il s'intégrer dans le projet plus global de Home Trainer ? Dans quelle mesure devra-t-il être adapté ?

Notre montage s'intègre dans le projet global du Home Trainer pour la rééducation des cyclistes qui ont subit un accident à vélo.<br>
Le montage devrait être adapté afin d'améliorer la fixation du capteur de pouls. La mesure n'est en effet pas assez précise si le capteur n'est pas bien fixé sur le doigt du patient. Il faudrait donc trouver un moyen pour bien fixer le capteur de pouls au doigt du patient lors de la mesure.<br><br>
Il serait également opportun de trouver un moyen d'augmenter la résistance du Home Trainer. Ainsi, l'effort du patient pourrait être plus soutenu.

# Ouverture : réflexion sur les futures améliorations possibles et les défis à relever

Une amélioration pourrait être d'utiliser des WebSockets pour afficher les données en temps réel sur un site web. Le site serait davantage personnalisable comparé au dashboard Node-Red car nous aurions développé notre propre interface.
De même, il aurait été intéressant de rechercher des interfaces alernatives à celles proposées par Node-RED. Nous aurions ainsi pu améliorer l’ergonomie et la flexibilité du système.

L'utilisation d'autres capteurs comme la carte RFID aurait permis davantage de fonctionnalités. Il aurait été intéressant de pouvoir créer des profils pour chaque utilisateur. Les bornes de l'intervalle de la moyenne BPM auraient pu être choisies en fonction du sexe, de l'âge et la forme générale de la personne (plutôt sportive ou non). La personne aurait également pu choisir au préalable ses deux musiques préférées, une en cas de succès et une autre en cas "d'échec". Une session HomeTrainer aurait ainsi pu être davantage personnalisable.

# Critique : qu'est-ce qui aurait pu être fait autrement, quelles sont les limites du système, etc ?

Nous avons rencontré quelques difficulté avec le capteur de pouls. Il ne relevait pas toujours des mesures cohérentes. Souvent, il renvoyait des valeurs BPM comme 200, 250 voire 500. Il semblait que les mesures se stabilisaient au bout d'une mesure d'au moins 1 minute.<br><br>

Nous aurions pu lancer un chronomètre depuis Arduino directement au lieu d'utiliser le composant horodatage de Node-RED. De cette façon, c'est le MQTT client qui aurait publié le temps qui passe sur un topic spécifique. Node-RED se serait inscrit à ce topic pour mettre à jour la barre de progression. La gestion du temps qui passe en aurait été simplifiée. <br>
* Envoi de l’horodatage directement depuis l’Arduino via un message MQTT, au lieu de le générer dans Node-RED avec un nœud Inject, afin d’améliorer la cohérence temporelle des données.