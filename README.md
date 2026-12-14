# Vialhollow

Puzzle de tri de fioles dark fantasy : verse les liquides jusqu'à ce que chaque fiole n'ait plus qu'une couleur, gagne des essences et restaure pièce par pièce l'échoppe en ruine d'un alchimiste.

## Jouer
Ouvre `index.html` dans un navigateur (mobile en portrait de préférence). Aucune installation : un seul fichier HTML + le dossier `img/`.

Pour tester en local avec un serveur :

```
python3 -m http.server 8000
```
puis ouvre http://localhost:8000

## Contenu
- 4 maîtrises : Apprenti, Alchimiste, Maître, Grand Maître (de 3 à 16 couleurs, brume)
- Échoppe en 3 pièces à restaurer, offrande quotidienne, skins de fioles
- Pubs récompensées et achats intégrés **simulés** (prototype)
- Sauvegarde dans le navigateur (`localStorage`, clé `vialhollow-save`)

## Visuels
Tous les visuels (fonds, objets, fioles, liquides, kit d'interface, logo) sont générés avec Canva ; les textes sont du texte réel dans le jeu.

## À faire avant sortie
Emballage Capacitor (Android/iOS), AdMob, RevenueCat, vérification du nom dans les stores et à l'INPI/EUIPO.
