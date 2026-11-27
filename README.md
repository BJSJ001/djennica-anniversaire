# Joyeux anniversaire Djennica

Page cadeau d'anniversaire : carte gâteau animée, voyage dans un trou de ver,
galaxie 3D en CSS avec un cœur néon, 7 souvenirs en photos polaroid et musique de fond.

## Réglages

En haut du `<script>` dans `index.html` :

| Constante | Rôle |
|---|---|
| `PRENOM` | prénom affiché sur l'accueil et dans la galaxie |
| `MESSAGE_ACCUEIL` | petit mot sous la carte (`**mot**` = mis en valeur) |
| `YT_VIDEO_ID` | identifiant de la vidéo YouTube utilisée comme musique |
| `YT_START_AT` | démarrer la chanson à X secondes |
| `YT_VOLUME` | volume de 0 à 100 |

Les souvenirs (photo, titre, texte) sont dans le tableau `MEMORIES`,
les messages en orbite dans `LABELS`.

## Notes

- La musique démarre au clic sur « OUVRIR » : c'est ce geste qui autorise
  le navigateur à jouer du son. Le bouton haut-parleur permet de couper.
- Les photos sont compressées à 850 px et intégrées directement dans le
  fichier — la page est autonome, aucun fichier externe à part la musique
  et les polices.
- La page est en `noindex` : accessible par son lien, mais absente des
  moteurs de recherche.
