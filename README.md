<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Salim Bouateli, systèmes embarqués et robotique, ENSEA" width="100%">
</picture>

**Je cherche un stage de fin d'études de 6 mois à partir de fin janvier 2027**, en systèmes embarqués ou en robotique, en Île-de-France.

[Me contacter sur LinkedIn](https://www.linkedin.com/in/salimbouateli)

## Projets

### Flotte de robots autonomes, stage de recherche à Madrid

Quatre TurtleBot3 qui se suivent en file. Chaque robot repère à la caméra le casque coloré de celui qui le précède ; quand il le perd de vue, le lidar prend le relais jusqu'à 3 s. Une interface permet de déployer, piloter et enregistrer les données des quatre robots.

*Robolabo, Universidad Politécnica de Madrid, 4 mois en 2026.*<br>
`ROS 2` `Python` `OpenCV` `Lidar` `Raspberry Pi`

**[Voir le code](https://github.com/SalimB80/Stage-2A)**

### Robot trieur de canettes, avec une IA dans le microcontrôleur

<img src="assets/carte-robot-canettes.png" alt="Routage de la carte électronique du robot" width="420" align="right">

Un robot conçu de zéro par une équipe de cinq : carte électronique, mécanique, firmware. J'ai travaillé sur l'IA qui le conduit vers la canette :

- réseau entraîné par renforcement (PPO) en simulation, puis converti en `int8` ;
- environ 6 Ko de poids et 600 µs par décision sur un STM32G431 ;
- en simulation, 91 parties gagnées sur 100, contre 92 avant conversion.

*ENSEA, projet en cours.*<br>
`C` `STM32` `FreeRTOS` `Python` `PPO`

**[Voir la partie IA](https://github.com/talha78500/2026_ESE_PROJET_TBD/tree/IA#ia-embarquée--conduite-par-apprentissage-par-renforcement-ppo)** · [Dépôt de l'équipe](https://github.com/talha78500/2026_ESE_PROJET_TBD)

<br clear="right">

### Casse-briques à deux joueurs sur FPGA

<img src="assets/casse-briques-fpga.png" alt="Partie de casse-briques à deux joueurs, version de simulation sur PC" width="420" align="right">

Le jeu tourne sous Linux, sur le processeur ARM d'une carte DE10-Nano. Le FPGA affiche les sprites en HDMI 720p et donne le rythme par une interruption à chaque image.

Le projet couvre toute la chaîne : Linux construit de zéro, drivers noyau, circuits en VHDL et jeu en C. Il a été réalisé avec l'aide d'un assistant IA, dont la part est détaillée dans le compte rendu.

*ENSEA, 2026.*<br>
`VHDL` `C` `Linux embarqué` `Cyclone V`

Dépôt privé, accès sur demande.

<br clear="right">

### Coupe de France de Robotique 2026

<img src="assets/carte-suivi-de-ligne.png" alt="Carte de suivi de ligne à 16 capteurs infrarouges" width="420" align="right">

Avec le club Ares ENSEA : 14ᵉ sur 89 équipes et première phase finale du club depuis 20 ans. J'ai conçu, soudé et mis au point la carte de suivi de ligne (16 capteurs infrarouges) et contribué au firmware temps réel.

`KiCad` `C` `STM32` `FreeRTOS`

**[Voir la carte](https://github.com/AresEnsea/2526_Projet2A_AresCFR/tree/main/Hardware/PCBs/Line_Follower)** · [Dépôt du club](https://github.com/AresEnsea/2526_Projet2A_AresCFR)

<br clear="right">

## Autres réalisations

| Projet | Contenu | Technologies |
|---|---|---|
| [Commande de moteur](https://github.com/ziyehia/2526_ESE_AAA_BOUATELI_ZEAITER) | Pont en H, PWM complémentaires, mesure de courant par DMA. En binôme. | C, STM32 |
| [Capteurs et liaison série](https://github.com/ziyehia/small_iot_system) | Température, pression et accélération lues en I²C, puis envoyées à un Raspberry Pi. En binôme. | C, STM32, Python |
| [Mini-shell Linux](https://github.com/zeroxy21/TP-de-Synth-se-Ensea-in-the-Shell) | Redirections, pipes, tâches de fond, en appels système. En binôme. | C, Linux |
| [Dungeon Crawler](https://github.com/SalimB80/jeu_java_1a) | Jeu 2D : déplacements, collisions, niveau lu dans un fichier. | Java |

## Compétences

**Embarqué** : C, STM32, FreeRTOS, Linux embarqué, VHDL<br>
**Robotique** : ROS 2, OpenCV, lidar, Gazebo<br>
**Électronique et mécanique** : KiCad, soudure CMS, Onshape<br>
**Langues** : français, anglais B2 (TOEIC 865), espagnol B1, arabe B1
