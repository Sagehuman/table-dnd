# Table D&D à distance

Table virtuelle pour jouer à Donjons et Dragons (5e) à distance, entre amis.

**Jouer :** https://sagehuman.github.io/table-dnd/

## Fonctionnalités
- Le MJ crée une partie et donne un code ; les joueurs rejoignent avec leur nom et ce code, sans compte.
- Fiche de personnage D&D 5e (caractéristiques, sauvegardes, compétences, attaques), inventaire et livre de sorts.
- Lancer de dés partagé, avec avantage/désavantage et jets cachés pour le MJ ; les dés tombent en animation sur la carte.
- Carte quadrillée avec pions, éditeur de murs et d'obstacles pour le MJ.
- Suivi de l'initiative et des rounds, PV des personnages et des monstres.
- Chat et journal partagés ; lien vers le salon vocal Discord.

## Technique
Une seule page (`index.html`) ; les données sont partagées en temps réel via Firebase Cloud Firestore.
La configuration Firebase incluse dans la page est publique par nature : l'accès est limité par les règles de sécurité Firestore du projet (lecture et écriture uniquement sous `games/`).
