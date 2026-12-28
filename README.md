# raccourci : site de présentation

Site statique (HTML, CSS et JavaScript, sans dépendance) présentant le projet
[raccourci](https://github.com/dspitech/ubuntu-raccourcis).

## Publication

Hébergé avec GitHub Pages : **Settings > Pages > Deploy from a branch > main > / (root)**.

## Mise à jour

Les 162 raccourcis sont embarqués dans `index.html` (constante `DATA`).
Après l'ajout de raccourcis dans le projet, régénérez la référence (`make docs`),
puis mettez à jour cette constante.
