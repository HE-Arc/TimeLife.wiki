# TimeLife - Spécifications détaillées

## Page d'accueil

Une fois connectée, l'utilisateur à accès à sa liste d'album qu'il a créé ainsi que la liste des albums où il possède une autorisateur de lecture.

![](https://md.narekushia.moe/uploads/upload_b81352599117340fa45a8a8e02ca0d4b.png)

## Page utilisateur

Chaque utilisateur possède un profile publique contenant son avatar, son nom ainsi qu'une description/présentation. Si l'utilisateur possède des albums publics, ils seront aussi affichés.

![](https://md.narekushia.moe/uploads/upload_fe20790a2b327c24145f4b9daf693316.png)

## Album 

Un album regroupe différentes photos. Celui-ci est par défaut privée, c'est-à-dire que seul l'utilisateur qui le créer à le droit de le voir. 

Il existe divers niveau de permission :
- Public : L'album est visible par tout le monde
- Privée : L'album est visible uniquement par son créateur

Le créateur de l'album peut cependant affiner les permissions et attribuer au cas par cas les permissions suivantes :
- Lecture : Droit de lecture pour un album privé
- Lecture/Ecriture : Droit de L/E pour un album privé ou public

## Vue Timeline

Cette vue se compose d'une ligne de temps (timeline) dans le sens horizontal.
La ligne au centre est aggrémentée de photos dans l'ordre chronologique de la date de l'image.

Sous chaque photo, une petite description ainsi qu'une localisation sur une minimap (si disponible) sera affiché. L'utilisateur pourra scroller (ou swipe sur téléphone) pour se déplacer dans la timeline.

![](https://md.narekushia.moe/uploads/upload_ba7dd29293121ee3a0b51166fc4635de.png)

Exemple en Vue:
- https://chars-mc.github.io/timeline-maker/

## Vue Carte

La vue contient une carte OpenStreetMap avec les marqueurs de toutes les photos de l'album dessus permettant ainsi de géolocaliser les photos de l'album.

![](https://md.narekushia.moe/uploads/upload_233560fccf917ec6113244628d7be93f.png)


## Vue Gallerie

Vue standard d'un album, celle d'une grille contenant les images.

![](https://md.narekushia.moe/uploads/upload_e82e7ad4bee1973956a100eb169c16a3.png)

## Vue d'édition/Vue single


Sur la vue Timeline/Gallerie, il est possible d'éditer/voir une image en gros plan.

La vue se compose :
- De l'image
- La date de la prise de vue
- Une description en Markdown
- Une carte montrant l'emplacement du cliché

Pour un utilisateur qui a uniquement des droit de lecture, il ne peut rien modifier.

Si celui-ci peut modifier, Il lui suffit de cliquer sur un bouton pour permettre l'édition des champs textes.

![](https://md.narekushia.moe/uploads/upload_cc4cebd01faca12d2716ed4968931d16.png)


### Upload

L'upload pourra se faire de manière groupée et en *drag'n'drop*.

Lors de l'upload, les données EXIF des images seront utilisés pour préremplir les champs. L'utilisateur pourra ensuite, s'il le désire modifier le contenu de ceux-ci avant la publication via la vue d'édition.

![](https://md.narekushia.moe/uploads/upload_1635955f97c3d5418bb93485effb2e49.png)

Exemple en Vue:
- https://vuejsexamples.com/a-photo-organizer-app-using-vue-similar-to-how-google-photos-does/

## Schéma BDD

![](https://md.narekushia.moe/uploads/upload_32ddd6b90d53191b4cbfacca7037ee6a.png)