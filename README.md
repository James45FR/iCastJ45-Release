# iCastJ45 - Release

Dépôt de distribution pour l'application iCastJ45 (Android Mirroring Control Hub).

- Télécharger l'application : [iCastJ45 4.5.2.rar](./iCastJ45%204.5.2.rar) (téléchargez l'archive pour l'utiliser).

**Ce dépôt GitHub (<https://github.com/James45FR/iCastJ45>) est la seule source officielle

du projet. Ne téléchargez pas de versions provenant de sites web non officiels, même si
leur nom contient `iCastJ45`.**

![screenshot](assets/logo_j45fr.png)

# iCastJ45 (v4.5.2)

<img src="app/data/iCastJ45.svg" width="128" height="128" alt="scrcpy" align="right" />

_prononcé "**scr**een **c**o**py**"_

Cette application permet de dupliquer l'écran (vidéo et audio) des appareils Android connectés via USB ou
[TCP/IP](doc/connection.md#tcpip-wireless) et de les contrôler à l'aide du
clavier et de la souris de l'ordinateur. Elle ne nécessite pas d'accès root ni d'application
installée sur l'appareil. Elle fonctionne sous _Linux_, _Windows_ et _macOS_.

[![Linux](https://img.shields.io/badge/Linux-download-orange?style=for-the-badge&logo=linux)](doc/linux0.md) [![Windows](https://img.shields.io/badge/Windows-download-blue?style=for-the-badge&logo=windows)](doc/windows0.md) [![macOS](https://img.shields.io/badge/macOS-download-brightgreen?style=for-the-badge&logo=apple)](doc/macos0.md)

![screenshot](assets/screenshot-debian-600.png)

## Ce logiciel se concentre sur :

- **légèreté** : affichage natif, uniquement l'écran de l'appareil

- **performances** : 30 à 120 images/s, selon l'appareil
  
![screenshot](assets/3.png)

- **qualité** : 1920 × 1080 ou supérieure

![screenshot](assets/2.png)

- 4K (Ultra HD) (limite la dimension à 3840px)
- 2K (Quad HD) (limite la dimension à 2560px)
- 1080p (Full HD) (1920px)
- 720p (HD) (1280px)
- 576p (Standard) (1024px)
- 480p (800px)

- **faible latence** : [35 à 70 ms][lowlatency]

- **temps de démarrage rapide** : environ 1 seconde pour l'affichage de la première image

- **non intrusive** : aucune application n'est installée sur l'appareil Android

- **avantages pour l'utilisateur** : aucun compte, aucune publicité, aucune connexion Internet requise

- **liberté** : logiciel libre et open source

[lowlatency] : https://github.com/Genymobile/scrcpy/pull/646

- Interface

![screenshot](assets/0.png)

Ses fonctionnalités incluent :

- [transmission audio](doc/audio.md) (Android 11 et versions ultérieures)

- [enregistrement](doc/recording.md)

- [Affichage virtuel](doc/virtual-display.md)

- Mise en miroir avec [écran éteint sur appareil Android](doc/device.md#turn-screen-off)

- [Copier-coller](doc/control.md#copy-paste) bidirectionnel

- [Qualité configurable](doc/video.md)

- [Mise en miroir de la caméra](doc/camera.md) (Android 12+)

- [Mise en miroir comme webcam (V4L2)](doc/v4l2.md) (Linux uniquement)

- Simulation physique du [clavier](hid-keyboard) et de la [souris](hid-mouse) (HID)

- Prise en charge des [manettes de jeu](doc/gamepad.md)

- Mode OTG](doc/otg.md)

- Et plus encore…

## Prérequis

L'appareil Android doit disposer au minimum de l'API 21 (Android 5.0).

La [transmission audio](doc/audio.md) est prise en charge à partir de l'API 30 (Android 11 et versions ultérieures).

## ---> Assurez-vous d'avoir [activé le débogage USB](enable-adb) sur votre ou vos appareils. <---

[enable-adb] : https://developer.android.com/studio/debug/dev-options#enable
