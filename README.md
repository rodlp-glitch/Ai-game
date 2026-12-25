# LE TILT

Une salle d'arcade en ligne : quatre flippers (Star Orbit, Kraken, Donjon, Astrolabe), un personnage à choisir, et les autres joueurs visibles en direct dans la salle.

**Jouer : https://rodlp-glitch.github.io/Ai-game/**

- Le jeu se charge dans le navigateur (téléphone ou ordinateur). La salle pèse environ 45 Mo ; chaque flipper se télécharge à la première partie.
- `?salon=code` dans l'adresse ouvre un salon privé.
- La présence des joueurs passe par des relais MQTT publics (EMQX, HiveMQ, Eclipse). Seuls le pseudo, le personnage, la position dans la salle, les scores et le mouvement de la bille sont envoyés, chiffrés avec le code du salon. Dans la salle commune, ce code est public.

Moteur : [Godot Engine](https://godotengine.org) (licence MIT).

Personnages humains : corps, peaux, coiffures et vêtements de [MakeHuman / MPFB](https://github.com/makehumancommunity/mpfb2) et de ses contributeurs (MargaretToigo, culturalibre, sonntag78), publiés sous licence CC0, via [humanforge](https://github.com/abdulrehman043/humanforge).
