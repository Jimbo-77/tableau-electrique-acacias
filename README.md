# tableau-electrique-acacias
représentation des tableaux électriques de la rénovation

## Contenu

- `index.html` : page web interactive autonome (HTML, CSS et JavaScript dans un seul fichier, sans dépendance). Un clic sur un module du tableau affiche sa fiche : calibre, référence Legrand, section, différentiel amont, usage, points desservis et remarques. Un clic sur un fil (liaisons dans le tableau, terre du parafoudre, départs des circuits) affiche la section et le type de conducteur à utiliser.

La page représente le tableau principal (4 rangées + coffret des télérupteurs) ainsi que la GTL (les combles n'ont qu'une arrivée en attente, alimentée par TD-C), avec le disjoncteur de branchement, le répartiteur modulaire (rangée 3) et ses liaisons vers les têtes de groupe, les peignes et les emplacements réservés aux télérupteurs connectés.

- `plan.html` : plan interactif du rez-de-chaussée et de l'étage (fonds de plan dans `plan/`). Un clic sur une lumière, une prise, une commande ou un appareil affiche sa fiche et son chemin jusqu'au tableau. Les données des circuits y sont recopiées depuis `index.html` : toute modification du tableau est à reporter dans les deux pages.

## Ajouter un module

1. Décrire l'appareil dans l'objet `E`, au début du script de `index.html` (fonctions `dj()` pour un disjoncteur, `id()` pour un interrupteur différentiel, `tl()` pour un emplacement de télérupteur).
2. Ajouter son repère dans la rangée voulue de `PANELS`, à sa place sur le rail.

Un disjoncteur placé après un interrupteur différentiel est automatiquement relié au peigne de cet ID.

## Voir la page

Ouvrir `index.html` dans un navigateur, ou activer GitHub Pages sur la branche `main`.
