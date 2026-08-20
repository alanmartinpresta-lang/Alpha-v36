# Alpha V36

Version fonctionnelle de base d'Alpha utilisée comme référence avant la branche V42.

## Contenu

- `index.html` — interface web complète.
- `app.js` — cœur d'Alpha V36.
- aucune dépendance npm ;
- aucune clé API obligatoire ;
- stockage local via `localStorage`.

## Lancer

### GitHub Pages

1. Créer un dépôt GitHub.
2. Mettre `index.html` et `app.js` à la racine.
3. Activer **Settings → Pages → Deploy from branch**.
4. Choisir la branche principale et le dossier `/ (root)`.
5. Ouvrir l'URL GitHub Pages fournie.

### Local

Ouvrir `index.html` dans un navigateur moderne. Pour une utilisation plus fiable des fonctions web du navigateur, GitHub Pages est préférable.

## Important

La version V36 est conservée comme **base fonctionnelle de référence**. Les expérimentations V42 ne sont pas incluses ici afin de ne pas remplacer une base testée par une branche encore en validation.

La mémoire d'Alpha est stockée localement dans le navigateur. Effacer les données du site peut donc effacer sa mémoire locale. Utiliser l'export de mémoire pour conserver un état.
