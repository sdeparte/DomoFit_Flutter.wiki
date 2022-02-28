# 👴 - Version 1
_Vidéo de présentation : https://www.youtube.com/watch?v=bnIrBO5Ndsw_

La première version du module permet une connection via Bluetooth avec une porté de 5 mètres environs. Cette version a pour inconvénient de nécessité d'être présent dans cette zone de porté pour pouvoir interagir avec le système.

# ✨ - Version 2
## 🔍 - Besoin
- Conserver les mêmes fonctionnalités que la version précédente (à l'exception de la connectivité Bluetooth).
- Pouvoir interagir avec le system depuis un réseau Wifi.
- Simplifier la connection avec un QRCode généré automatiquement.

## 💻 - Environnement
- Language de développement : Flutter
- IDE : IntellJ IDEA
- Smartphone de test : Pixel 6 Pro

## 🔥 - Conception
### 🚀 - Repartir de la version 1
...

### 🤘 - Lecture du QRCode
...

### 📨 - Protocole de communication
Le système embarque un serveur WebSocket, il nous faut donc nous connecter à ce dernier et mettre en place la syntaxe de communication.
J'ai mis en place la suivante :
- A l'initiative du client (l'application) :
  - `LUM STATE` : Demande au système si  l'éclairage est allumé ou non.
  - `ALW STATE` : Demande au système si il est en mode "toujours allumé" ou non.
  - `[PROTOCOL] [ADDRESS] [COMMAND]` : Demande au système d'envoyer la commande [COMMAND] via InfraRouge à l'adresse [ADDRESS], en utilisant le protocole [PROTOCOL].
- A l'initiative du serveur (le système) :
  - `LUM [0|1]` : Informe si l'éclairage est allumé ou non.
  - `ALW [0|1]` : Informe si le système est en mode "toujours allumé" ou non.
  - `[PROTOCOL] [ADDRESS] [COMMAND]` : Informe que le système a détecté la commande [COMMAND] via InfraRouge de l'adresse [ADDRESS], dans le protocole [PROTOCOL].