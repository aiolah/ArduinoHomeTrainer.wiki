# Module santé rééducation Arduino 
## Introduction
Ce projet repose sur un module basé sur Arduino/ESP32 capable de mesurer le rythme cardiaque en temps réel à l’aide d’un capteur de pulsations. Les données collectées sont transmises via le protocole MQTT vers un broker distant, permettant leur exploitation dans Node-RED et son dashboard web pour le suivi en temps réel.

Le système intègre également un bouton physique pour lancer ou arrêter la prise de mesure, ainsi qu’un buzzer et des LEDs pour fournir un retour immédiat à l’utilisateur. En fonction de la fréquence cardiaque moyenne reçue, le module déclenche automatiquement des mélodies emblématiques (thèmes de Star Wars ou Zelda), offrant une interaction ludique et immersive.
![20251120_094508](https://github.com/user-attachments/assets/2c24238b-adab-43ac-8f9b-c086d047f8ca)

## Diagramme du projet
(à faire)

## Prérequis
* Vous devez être familiarisé avec ESP32 / Arduino – notamment la programmation de base et la configuration des broches à l’aide des fiches techniques des composants.
* Vous devez avoir une carte ESP32 correctement configurée dans l’IDE Arduino ou l'IDE VisualStudioCode et être capable de téléverser un programme via USB.
* Vous devez disposer d’un réseau WiFi fonctionnel pour connecter l’ESP32 à Internet.
* Vous devez savoir utiliser des composants électroniques de base : capteur de pulsations KY039HS, bouton poussoir, LEDs (avec la résistance adéquate) et le haut-parleur GT520.
* Vous devez comprendre ce qu’est le protocole MQTT et le fonctionnement du modèle publication/abonnement.
* Vous devez avoir accès à un broker MQTT (public ou local) pour l’échange des données.
* Vous devez avoir Node-RED installé sur un serveur ou un Raspberry Pi afin de traiter, visualiser et afficher les données de fréquence cardiaque sur un tableau de bord.
* Des connaissances de base en IoT (objets connectés) sont recommandées.

## Les composants nécessaires
Voici la liste des composants nécessaire au projet : 
| Composant | Référence / Modèle | Rôle dans le projet |
|----------|-------------------|---------------------|
| Carte microcontrôleur | [Arduino UNO R4 Mini WiFi](https://docs.arduino.cc/resources/datasheets/ABX00087-datasheet.pdf) | Cerveau du système : acquisition du rythme cardiaque, gestion du bouton, des LEDs, du haut-parleur et communication WiFi/MQTT |
| Capteur de pulsations | [KY-039 HS](https://joy-it.net/files/files/Produkte/SEN-KY039HS/SEN-KY039HS-Manual-21-05-19.pdf) | Mesure du rythme cardiaque par détection optique (capteur infrarouge) |
| Bouton poussoir | [fonctionnement du bouton](https://arduino.blaisepascal.fr/le-bouton-poussoir/) | Démarrage et arrêt de la prise de mesure du pouls |
| LEDs | [LED + résistance (≈220 Ω)](https://arduino.blaisepascal.fr/cabler-une-led/)| Indication visuelle lors de la détection d’un battement cardiaque |
| Haut-parleur / Buzzer | [GT520](https://www.gotronic.fr/pj2-38027-gt0520-3116.pdf) | Restitution sonore : battements cardiaques et lecture de mélodies |
| Broker MQTT | Broadcast (via Internet) | Transmission des données de rythme cardiaque vers Node-RED |
| Câbles | [Grove / Dupont](https://makeradvisor.com/tools/jumper-wires-kit-120-pieces/) | Connexion des composants à la carte Arduino |
| Breadboard | — | Prototypage et montage sans soudure |
| Alimentation | USB / 5V | Alimentation de la carte Arduino et des composants |

 |

