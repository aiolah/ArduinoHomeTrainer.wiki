# Module santé rééducation Arduino 
## Introduction
Ce projet repose sur un module basé sur Arduino/ESP32 capable de mesurer le rythme cardiaque en temps réel à l’aide d’un capteur de pulsations. Les données collectées sont transmises via le protocole MQTT vers un broker distant, permettant leur exploitation dans Node-RED et son dashboard web pour le suivi en temps réel.

Le système se lance en musique avec le son d'une ouverture de coffre dans les jeux The Legend of Zelda. Le système intègre également un bouton physique pour lancer la prise de mesure, ainsi qu’un buzzer et une LED pour fournir un retour immédiat à l’utilisateur. En fonction de la fréquence cardiaque moyenne reçue, le module déclenche automatiquement des mélodies emblématiques (thèmes de Star Wars), offrant une interaction ludique et immersive.<br><br>
![Image Wiki](https://github.com/user-attachments/assets/76262112-5c04-4000-9c4b-c0aa548cf9cf)
<br>

## Diagrammes du projet
### Topic homeTrainerCastres/Group2-A/Bouton
<!-- <img width="1228" height="220" alt="bouton" src="https://github.com/user-attachments/assets/63add383-ac7f-441d-a459-718294e59180" />-->
<img width="1150" height="206" alt="Topic Bouton (1)" src="https://github.com/user-attachments/assets/d5e39764-e7cb-4e98-9517-3c5946c6858d" />

### Topic homeTrainerCastres/Group2-A/Cœur
<!-- <img width="1163" height="505" alt="Coeur" src="https://github.com/user-attachments/assets/210ece80-05c9-4b1c-af22-2a3ff08bd5f6" />-->
<img width="1149" height="499" alt="Topic Coeur (1)" src="https://github.com/user-attachments/assets/c122e37d-c877-459e-942d-984c1f34d719" />

### Topic homeTrainerCastres/Group2-A/AverageBPM
<img width="998" height="249" alt="AverageBPM" src="https://github.com/user-attachments/assets/7dde2254-c36d-4670-a53b-9e186e03eb2b" />

### Topic homeTrainerCastres/Group2-A/StopMeasure
<!-- <img width="1355" height="398" alt="StopMeasure" src="https://github.com/user-attachments/assets/19cc72c8-291c-4724-91c1-4c464e1c45d0" />-->
<img width="1150" height="338" alt="Topic StopMeasure (1)" src="https://github.com/user-attachments/assets/b3c824c7-0229-43e0-be28-15768081b531" />

## Prérequis
* Vous devez être familiarisé avec ESP32 / Arduino – notamment la programmation de base et la configuration des broches à l’aide des fiches techniques des composants.
* Vous devez avoir une carte ESP32 correctement configurée dans l’IDE Arduino ou l'IDE VisualStudioCode (via PlatformIO) et être capable de compiler et téléverser le firmware.
* Vous devez disposer d’un réseau WiFi fonctionnel pour connecter l’ESP32 à Internet.
* Vous devez savoir utiliser des composants électroniques de base : capteur de pulsations KY039HS, bouton poussoir, LEDs (avec la résistance adéquate) et le haut-parleur GT520.
* Vous devez comprendre ce qu’est le protocole MQTT et le fonctionnement du modèle publication/abonnement.
* Vous devez avoir accès à un broker MQTT (public ou local) pour l’échange des données.
* Vous devez avoir Node-RED installé sur un serveur ou un Raspberry Pi afin de traiter, visualiser et afficher les données de fréquence cardiaque sur un tableau de bord.
* Des connaissances de base en IoT (objets connectés) sont recommandées.

- [Installer Node-RED](https://nodered.org/docs/getting-started/local)
- Librairie à inclure dans PlatformIO : PubSubClient

## Les composants nécessaires
Voici la liste des composants nécessaire au projet : 
| Composant | Référence / Modèle | Rôle dans le projet |
|----------|-------------------|---------------------|
| Carte microcontrôleur | [Arduino UNO R4 Mini WiFi](https://docs.arduino.cc/resources/datasheets/ABX00087-datasheet.pdf) | Cerveau du système : acquisition du rythme cardiaque, gestion du bouton, des LEDs, du haut-parleur et communication WiFi/MQTT |
| Capteur de pulsations | [KY-039 HS](https://joy-it.net/files/files/Produkte/SEN-KY039HS/SEN-KY039HS-Manual-21-05-19.pdf) | Mesure du rythme cardiaque par détection optique (capteur infrarouge) |
| Bouton poussoir | [Fonctionnement du bouton](https://arduino.blaisepascal.fr/le-bouton-poussoir/) | Démarrage de la prise de mesure du pouls |
| LEDs | [LED + résistance (≈380 Ω)](https://arduino.blaisepascal.fr/cabler-une-led/)| Indication visuelle lors de la détection d’un battement cardiaque |
| Haut-parleur / Buzzer | [GT520](https://www.gotronic.fr/pj2-38027-gt0520-3116.pdf) | Restitution sonore : battements cardiaques et lecture de mélodies. Potentiomètre de volume inclus |
| Broker MQTT | Broadcast (via Internet) | Transmission des données de rythme cardiaque vers Node-RED |
| Câbles | [Grove / Dupont](https://makeradvisor.com/tools/jumper-wires-kit-120-pieces/) | Connexion des composants à la carte Arduino |
| Breadboard | — | Prototypage et montage sans soudure |
| Alimentation | USB / 5V | Alimentation de la carte Arduino et des composants |

## Tableaux des connexions et câblages

| Composant | Broche du composant | Broche Arduino | Remarque |
|---------|---------------------|---------------|----------|
| Capteur de pulsations KY-039 HS | VCC | 5V | Alimentation du capteur |
| Capteur de pulsations KY-039 HS | GND | GND | Masse commune |
| Capteur de pulsations KY-039 HS | Signal (OUT) | A0 | Lecture analogique du pouls |
| LED | Anode (+) | D13 | LED s’allume à chaque battement détecté |
| LED | Cathode (–) | GND (via résistance ~380 Ω) | Résistance de protection |
| Bouton poussoir | Borne 1 | D10 | Détection appui bouton |
| Bouton poussoir | Borne 2 | GND | Utilisation de INPUT_PULLUP |
| Haut-parleur / Buzzer GT520 | S | D7 | Sortie sonore (tone) |
| Haut-parleur / Buzzer GT520 | VCC | 5V | Alimentation du buzzer |
| Haut-parleur / Buzzer GT520 | GND | GND | Masse |
| Breadboard | Rail + | 5V | Distribution alimentation |
| Breadboard | Rail – | GND | Masse commune |

## Schéma électrique

![Circuit Arduino_final_final](https://github.com/user-attachments/assets/e1ccb791-e200-4dda-89fb-e934761161d1)

## Flow Node-RED

<img width="1116" height="812" alt="Interface_Node-Red" src="https://github.com/user-attachments/assets/32b85df3-0a53-4687-a3e2-49ad53fda1aa" /><br><br>
<img width="960" height="540" alt="Dashboard_NodeRed (1)" src="https://github.com/user-attachments/assets/121fa7d5-479c-4f6a-8b72-df1326f1efd9" />

Les différents composants Node-RED permettent de :

- Définir une durée pour la prise de pouls en secondes via un formulaire
- Annoncer par une voix robot la durée sélectionnée et prévenir que la mesure peut être lancée
- Afficher une notification au commencement de la mesure
- Mettre à jour le temps écoulé tout au long de la mesure
- Mettre à jour la barre de progression en fonction de la durée choisie et du temps passé
- Afficher le dernier pouls relevé sur une jauge
- Tracer un graphique de l'évolution du pouls en fonction du temps
- Mettre à jour la moyenne BPM calculée pendant la mesure
- Afficher une notification à la fin de la mesure

## Explications du code

### S'inscrire aux topics
```c#
mqtt_client.subscribe(mqtt_topic5);
mqtt_client.subscribe(mqtt_topic6);
mqtt_client.subscribe(mqtt_topic7);
mqtt_client.subscribe(mqtt_topic8);
```

Ce code situé dans la fonction `connectToMQTTBroker()` permet au client MQTT de s'inscire sur les topics 5, 6, 7 et 8, soit les 4 topics mentionnés plus haut dans ce wiki.

### Détecter le pouls
```c#
// Heartbeat detection
if(measureStarted)
{
  if(heartbeatDetected(analogPin, delayMsec))
  {
    heartRateBPM = 60000 / beatMsec;

    if(heartRateBPM > 30 && heartRateBPM < 150)
    {
      // Light the LED when a heartbeat is detected
      digitalWrite(ledPin, HIGH);
      // Play a sound when a hearbeat is detected
      tone(buzzerPin, H7, 5);

      String msgCoeur = String(heartRateBPM);
      mqtt_client.publish(mqtt_topic5, msgCoeur.c_str());

      Serial.print("Puls erkannt: ");
      Serial.println(heartRateBPM);
    }

    beatMsec = 0;
  }
  else
  {
    digitalWrite(ledPin, LOW);
  }

  delay(delayMsec);
  beatMsec += delayMsec;
}
```

Ce code situé dans la fonction `loop()` permet de récupérer le pouls détecté par le capteur. Si le pouls se situe dans l'intervalle ]30;50[, la LED s'allume et le buzzer joue un son (BEEP !). On publie ensuite le pouls sur le topic `homeTrainerCastres/Group2-A/Coeur` pour que Node-RED affiche la valeur sur la jauge et le graphique. Node-RED stocke également la valeur reçue pour calculer la moyenne du BPM.

### Musique de fin

```c#
// Quand on reçoit la moyenne : on joue une musique
if(averageBPMreceived)
{
  if(averageBPM > 100)
  {
    Serial.println("MUSIQUE IMPERIAL MARCH");
    playImperialMarch();
  }
  else
  {
    Serial.println("MUSIQUE THEME FORCE");
    playForceTheme();
  }
   averageBPMreceived = false;
}
```

Une fois que le MQTT client a reçu la moyenne BPM, le buzzer joue une musique spécifique. Si la moyenne est supérieure à 100, le buzzer joue la Marche Impériale. Sinon, le buzzer joue le Thème de la Force.