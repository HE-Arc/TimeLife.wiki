## Introduction

Ce document s'inscrit dans le cadre du projet Laravel et VueJS du cours de développement web de 3ème année.

### Membres

- Corentin Faivre 
- Massimo Ferro 
- Alexia Montavon 

## Description du projet

Le projet Laravel/VueJS consiste en la conception et la réalisation d'une application web se basant sur le framework [Laravel](https://laravel.com/) pour le backend et [VueJS](https://vuejs.org/) pour le frontend.

### TimeLife
TimeLife est une web-app permettant à ses utilisateurs de partager et modifier entre eux des albums sous forme de timeline. Les utilisateurs ajouterons des photos qui seront automatiquement placés dans la timeline en fonction de leurs métadonnées EXIF. Si les images n'en possèdent pas, l'utilisateur pourra les ajouter manuellement pour chaque photos.

Chaque élément de la timeline peut être composée de :
- Une photo
- Une description en Markdown 
- Une date (timestamp)
- Des coordonées GPS (Longitude-Latitude)

Vues disponibles pour les albums photos :
- Gallerie traditionelle
- Timeline
- Affichage sur carte geographique
- Mode souvenir
- Mode cadre photo

### Contraintes
Le projet est libre, chaque groupe peut choisir le thème de son choix qui respecte ces deux contarintes :

- Le backend doit être développé en Laravel
- Le frontend doit être développé en VueJS

## Objectifs
Ci-dessous les objectifs du projet dans leur ordre d'importance.

### Principal

- Création d'utilisateurs
- Création d'albums
- Extraction des données EXIF des photos
- Conversion HTML<->Markdown pour les descriptions
- Liens d'amitiés pour partager des albums
- Ligne de vie de utilisateurs pour trouver dans un certain ordre ces albums

### Secondaire

- Gestion de commentaires sous un album / une photo / une vidéo
- Une vue gallerie photo de la timeline contenant uniquement les images (comme un album standard)

### Tertiaire 

- Mode souvenir (comme sur Facebook), petite notification de type : "c'était il y 2 ans"
- Mode cadre, création d'un cadre photo en fusionnant plusieurs photos