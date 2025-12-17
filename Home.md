# Module santé rééducation Arduino 
## Introduction
Ce projet repose sur un module basé sur Arduino/ESP32 capable de mesurer le rythme cardiaque en temps réel à l’aide d’un capteur de pulsations. Les données collectées sont transmises via le protocole MQTT vers un broker distant, permettant leur exploitation dans Node-RED et son dashboard web pour le suivi en temps réel.

Le système intègre également un bouton physique pour lancer ou arrêter la prise de mesure, ainsi qu’un buzzer et des LEDs pour fournir un retour immédiat à l’utilisateur. En fonction de la fréquence cardiaque moyenne reçue, le module déclenche automatiquement des mélodies emblématiques (thèmes de Star Wars ou Zelda), offrant une interaction ludique et immersive.<br><br>
![Image Wiki](https://github.com/user-attachments/assets/76262112-5c04-4000-9c4b-c0aa548cf9cf)
<br>

## Diagramme du projet
### Topic Bouton
<img width="1305" height="289" alt="Bouton" src="https://github.com/user-attachments/assets/1fe93dbe-aa26-4654-940b-1c8a3e4f2f54" />

### Topic Cœur
<img width="1292" height="576" alt="Coeur" src="https://github.com/user-attachments/assets/3d68614d-9c99-4d7c-b677-c79a9f09a62b" />

### Topic AverageBPM
<img width="1130" height="319" alt="AverageBPM" src="https://github.com/user-attachments/assets/66b48b7d-f5a3-4ceb-980e-64793663a604" />

### Topic StopMeasure
<img width="1322" height="385" alt="StopMeasure" src="https://github.com/user-attachments/assets/098f00a8-8046-4c41-b28d-2a3f7e4c4b9d" />

## Prérequis
* Vous devez être familiarisé avec ESP32 / Arduino – notamment la programmation de base et la configuration des broches à l’aide des fiches techniques des composants.
* Vous devez avoir une carte ESP32 correctement configurée dans l’IDE Arduino ou l'IDE VisualStudioCode (via PlatformIO) et être capable de compiler et téléverser le firmware.
* Vous devez disposer d’un réseau WiFi fonctionnel pour connecter l’ESP32 à Internet.
* Vous devez savoir utiliser des composants électroniques de base : capteur de pulsations KY039HS, bouton poussoir, LEDs (avec la résistance adéquate) et le haut-parleur GT520.
* Vous devez comprendre ce qu’est le protocole MQTT et le fonctionnement du modèle publication/abonnement.
* Vous devez avoir accès à un broker MQTT (public ou local) pour l’échange des données.
* Vous devez avoir Node-RED installé sur un serveur ou un Raspberry Pi afin de traiter, visualiser et afficher les données de fréquence cardiaque sur un tableau de bord.
* Des connaissances de base en IoT (objets connectés) sont recommandées.

- [Installer Node-Red](https://nodered.org/docs/getting-started/local)
- Librairie à inclure dans PlatformIO : PubSubClient

## Les composants nécessaires
Voici la liste des composants nécessaire au projet : 
| Composant | Référence / Modèle | Rôle dans le projet |
|----------|-------------------|---------------------|
| Carte microcontrôleur | [Arduino UNO R4 Mini WiFi](https://docs.arduino.cc/resources/datasheets/ABX00087-datasheet.pdf) | Cerveau du système : acquisition du rythme cardiaque, gestion du bouton, des LEDs, du haut-parleur et communication WiFi/MQTT |
| Capteur de pulsations | [KY-039 HS](https://joy-it.net/files/files/Produkte/SEN-KY039HS/SEN-KY039HS-Manual-21-05-19.pdf) | Mesure du rythme cardiaque par détection optique (capteur infrarouge) |
| Bouton poussoir | [fonctionnement du bouton](https://arduino.blaisepascal.fr/le-bouton-poussoir/) | Démarrage de la prise de mesure du pouls |
| LEDs | [LED + résistance (≈380 Ω)](https://arduino.blaisepascal.fr/cabler-une-led/)| Indication visuelle lors de la détection d’un battement cardiaque |
| Haut-parleur / Buzzer | [GT520](https://www.gotronic.fr/pj2-38027-gt0520-3116.pdf) | Restitution sonore : battements cardiaques et lecture de mélodies |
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
| LED | Anode (+) | D13 | LED s’allume à chaque battement |
| LED | Cathode (–) | GND (via résistance ~380 Ω) | Résistance de protection |
| Bouton poussoir | Borne 1 | D10 | Détection appui bouton |
| Bouton poussoir | Borne 2 | GND | Utilisation de INPUT_PULLUP |
| Haut-parleur / Buzzer GT520 | VCC | D7 | Sortie sonore (tone) |
| Haut-parleur / Buzzer GT520 | GND | GND | Masse |
| Breadboard | Rail + | 5V | Distribution alimentation |
| Breadboard | Rail – | GND | Masse commune |

## Schéma électrique

<img width="606" height="822" alt="Capture d'écran 2025-12-16 223401" src="https://github.com/user-attachments/assets/2a667744-c473-40f8-b6be-4d5f11464c07" />

## Flow Node-Red

<img width="1116" height="812" alt="Interface_Node-Red" src="https://github.com/user-attachments/assets/32b85df3-0a53-4687-a3e2-49ad53fda1aa" />

## Explications du code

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

Ce code situé dans la fonction `loop()` permet de récupérer le pouls détecté par le capteur. Si le pouls se situe dans l'intervalle ]30;50[, la LED s'allume et le buzzer joue un son (BEEP !). On publie ensuite le pouls sur le topic `homeTrainerCastres/Group2-A/Coeur` pour que Node-Red affiche la valeur sur la jauge et le graphique. Node-Red stocke également la valeur reçue pour calculer la moyenne du BPM./Coeur` pour que Node-Red affiche la valeur sur la jauge et le graphique. Node-Red stocke également la valeur reçue pour calculer la moyenne du BPM.