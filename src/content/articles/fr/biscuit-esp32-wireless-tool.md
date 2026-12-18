---
title: 'J’ai construit un outil de sécurité WiFi et Bluetooth à 20 € avec un ESP32 et une batterie externe'
date: 2026-12-17
summary: "Comment j’ai transformé une carte Seeed XIAO ESP32-C5, une antenne bi-bande et une batterie externe en un scanner sans fil de poche sous le firmware Biscuit, avec un tour d’horizon de ce qu’il sait détecter et faire."
category: hardware
tags: [esp32, wifi, bluetooth, ble, hardware, flipper-zero]
draft: false
---

> **Remarque :** je n’ai fait tourner ceci que sur mon propre réseau et mes propres appareils. La désauthentification, l’usurpation BLE et les faux portails captifs sont illégaux à utiliser contre tout ce qui ne vous appartient pas ou que vous n’êtes pas autorisé à tester.

## De quoi il s’agit

J’ai construit un outil de sécurité sans fil de poche pour environ 20 € de matériel : une carte de développement, une antenne bi-bande et une batterie externe que j’avais déjà. Il tourne sous le firmware ouvert **Biscuit** et se pilote depuis une application Android via Bluetooth : une fois configuré, il n’a ni écran ni câble. Il couvre l’essentiel de la partie sans fil d’un Flipper Zero à 180 €, c’est-à-dire le WiFi et le Bluetooth, qui sur un Flipper nécessitent une carte d’extension séparée.

![L’appareil terminé : un XIAO ESP32-C5 avec une antenne bi-bande, scotché à une batterie externe, à côté de l’application Biscuit Manager](/images/biscuit/device.jpg)

Il fait aussi les attaques, mais une grande partie se contente d’écouter : voir ce qui émet autour de soi, des réseaux WiFi aux traceurs Bluetooth.

## Pourquoi je l’ai construit

Surtout par curiosité, et parce que ça coûte presque rien. Le sans-fil est un angle mort dans beaucoup de travail en SOC : on lit des choses sur les attaques de désauthentification ou les portails captifs, mais on voit rarement à quoi ça ressemble vraiment. Pour à peu près le prix d’un déjeuner, je pouvais construire l’objet qui produit ces signaux et les observer dans mon propre lab.

Le côté détection a été une bonne surprise. Il repère aussi les AirTags cachés, les skimmers et les points d’accès malveillants, ce qui le rend vraiment pratique à avoir dans un sac, et pas seulement un jouet de lab.

## Le matériel

| Élément | Ce que c’est | Prix indicatif |
| --- | --- | --- |
| [Seeed Studio XIAO ESP32-C5](https://www.seeedstudio.com/) | Carte de développement WiFi bi-bande (2,4 GHz + 5 GHz) et Bluetooth LE, avec connecteur d’antenne externe | environ 7 € |
| Antenne bi-bande 8 dBi + pigtail U.FL/IPEX | Lui donne une vraie portée en 2,4 et 5 GHz | environ 6 € |
| N’importe quelle batterie externe USB-C | L’alimente ; aucun écran nécessaire | j’en avais déjà une |

Le total tourne autour de 18 à 20 € selon la batterie externe. Le tout est maintenu par une bande de ruban adhésif isolant, ce qui lui va très bien.

L’ESP32-C5 a son importance ici : c’est la puce bi-bande, donc l’appareil peut voir et travailler sur les réseaux 5 GHz, pas seulement en 2,4 GHz. Beaucoup de montages ESP32 moins chers sont limités au 2,4 GHz.

## Flasher le firmware

Pas de toolchain, pas de soudure. Le firmware Biscuit se flashe directement depuis le navigateur avec le flasheur web [espterminator.com](https://espterminator.com/) : on branche la carte à un ordinateur en USB-C, on choisit la carte, et on flashe. Cela prend deux minutes.

## Appairer l’application

Tout ce qui suit le flashage se passe depuis l’application Android **Biscuit Manager**, qui communique avec la carte en Bluetooth LE. Le tableau de bord affiche l’état de l’appareil, la version du firmware et la puissance du signal, avec des boutons de lancement rapide pour les actions courantes et des onglets en bas : Dashboard, Wardrive, WiFi, Bluetooth et Misc.

Une fois appairée, la carte vit dans votre poche ou votre sac sur sa batterie externe, et vous pilotez l’ensemble depuis votre téléphone.

## Ce qu’il sait faire

Voici le tour d’horizon. Je détaillerai chacun de ces points dans un prochain article ; ceci est la carte générale.

### WiFi

![L’onglet des sniffers WiFi : scan des points d’accès, des stations, capture des trames probe et beacon](/images/biscuit/wifi-sniffers.jpg)

**Reconnaissance (passive) :** scanner les points d’accès et les stations connectées, capturer les trames probe et beacon, capturer les handshakes WPA (EAPOL/PMKID), surveiller et compter les paquets, analyser l’usage des canaux, et détecter d’autres gadgets de hacking sur les ondes comme un Pwnagotchi ou un WiFi Pineapple.

Voici un vrai scan depuis mon appartement, SSID floutés : 79 points d’accès en 2,4 et 5 GHz, avec pour chacun le canal, la bande, la sécurité et la puissance du signal. Cette partie se contente d’écouter, et c’est là que commence l’intérêt défensif : vous voyez tous les réseaux et tous les points d’accès malveillants autour de vous.

![Un scan de points d’accès WiFi montrant 79 réseaux avec canal, bande, sécurité et puissance du signal, SSID floutés](/images/biscuit/ap-scan.jpg)

**Attaques (actives, lab uniquement) :** désauthentification avec plusieurs modes, beacon spam, flood de probe requests, tests de trames malformées, attaques d’association « sleep », annonces de changement de canal, et un module de portail captif Evil Portal / Karma. Ce sont celles qu’il est illégal de diriger contre quelqu’un d’autre.

![L’onglet des attaques WiFi, avec deauth, beacon spam et portail captif](/images/biscuit/wifi-attacks.jpg)

**Scanners réseau :** une fois sur un réseau, il peut faire un balayage ping, un scan ARP, un scan de ports, et chercher les services SSH et Telnet. De la reconnaissance basique pour laquelle on sortirait normalement nmap.

### Bluetooth

![L’onglet des sniffers Bluetooth : traceurs Find My, détection de Flipper Zero, détection de skimmers](/images/biscuit/bluetooth-detection.jpg)

C’est côté Bluetooth que la **détection** devient vraiment utile :

- **Traceurs cachés :** repérer les AirTags et autres traceurs Find My / DULT à proximité. C’est le cas d’usage anti-pistage.
- **Skimmers de carte :** détecter les modules Bluetooth qu’utilisent les skimmers de carte bancaire.
- **Autres gadgets :** repérer les Flipper Zero, lunettes connectées Meta et SmartTags à proximité, et (avec un firmware plus récent) davantage.
- **Détection Axon :** signaler les caméras-piétons Axon et autres BLE des forces de l’ordre.

**Attaques (lab uniquement) :** la famille des « spam » BLE, qui usurpe les fenêtres d’appairage des appareils Apple (Sour Apple), Windows (Swift Pair), Samsung et Google Fast Pair, plus l’usurpation de Flipper Zero, le clonage d’AirTag, et un « beeper » qui fait sonner les appareils Find My à proximité.

### Misc

![L’onglet Misc : reconnaissance de mesh 802.15.4, détection de drones, terminal](/images/biscuit/misc.jpg)

L’onglet fourre-tout, et certaines des parties les plus intéressantes :

- **Détection de drones** via le WiFi et le Remote ID BLE que les drones sont désormais tenus de diffuser.
- **Reconnaissance de mesh 802.15.4** pour les réseaux domotiques Zigbee, Thread et Matter.
- **Détection Flock** pour les caméras automatiques de lecture de plaques et de surveillance.
- **Un terminal brut** pour envoyer des commandes à la carte et observer son trafic directement.

Quelques fonctionnalités sont grisées pour moi parce qu’elles réclament une autre gamme de matériel (les cartes « Pro » et « Ultra ») ou un firmware plus récent, par exemple l’automatisation HID et le suivi d’avions ADS-B. Mon montage est la version XIAO toute simple, et je préfère le dire plutôt que de faire croire le contraire.

### Wardrive

Il y a aussi un onglet Wardrive qui enregistre ce qu’il voit en l’associant au GPS, le classique cas d’usage « cartographier les réseaux en se déplaçant », qui se marie avec les fonctions de scan ci-dessus.

## La suite

Cet article est le tour d’horizon. Dans un second article, je veux reprendre chaque fonctionnalité une par une : comment une attaque de désauthentification fonctionne réellement au niveau de la trame, ce qu’un Evil Portal capture et comment le repérer, comment la détection de traceurs lit les annonces BLE, et, pour chaque attaque, comment la détecter et s’en défendre côté blue team. Cette dernière partie est toute la raison d’être de ce montage.

Si vous voulez l’essayer vous-même : un XIAO ESP32-C5, une antenne, le flasheur [espterminator](https://espterminator.com/) et l’application Biscuit Manager constituent toute la liste de courses. Gardez-le simplement pointé vers votre propre matériel.
