# Carte physique : le berger

Images de la carte « Carte physique » de l'écran Acaba (code : sections 11.6 et 11.7 de `index.html`).
La carte est dessinée en direct dans un canvas, au format 9:16 : il y a trop de combinaisons de muscles pour des vidéos.

- `base` : le berger au niveau 0.
- `pecs-N`, `dos-N`, `epaules-N`, `biceps-N`, `triceps-N`, `avant-bras-N`, `abdos-N` : calque du muscle au palier N (1 à 3), recadré. Sa position est dans la table `POS`.
- `flancs-pecs-N` : remplace le dos quand les pecs sont au palier 2 ou plus et le dos à 0 ou 1.
- `triceps-dos-fin-N` : remplace les triceps quand le dos est à 0 et les pecs à 0 ou 1.
- `epaules-sur-biceps-N` : remplace les épaules dès que les biceps ont un palier.
- `g1` à `g12` (groupies), `p1` à `p6` (photographes) : `-0` au repos, `-1` en action. Dimensions dans la table `META`.
- `decor`, `nuage-*`, `mouette-*`, `ecume-*` : la plage.

Ne pas renommer ni recadrer ces fichiers sans mettre à jour les tables du code.

## Règles

- Un palier est atteint avec au moins le poids demandé **et** le nombre de reps minimum à la série 4.
- Les abdos suivent la moyenne des six muscles, arrondie.
- Une personne de plus arrive sur la plage à chaque palier (18 au total).
- Réglages : `etat.objectifs`. Paliers déjà fêtés : `etat.objectifsVus`. Les deux suivent l'export et l'import.
