# Face B

Atelier de pochettes pour vinyle 12 pouces (33 tours), dans le navigateur. Rien à installer, aucun compte.

## Ce qu'on peut faire

- **Pochette** simple ou double album ouvrant : devant, dos, tranche, intérieur, obi, sticker, finitions (dorure, vernis, relief)
- **Disque** : couleur du vinyle, macarons des faces A à D, obis numérotés portant chacun un fragment du morceau
- **Encarts** : sous-pochette, livret de 4 à 24 pages, poster
- **Rendus** : aperçu 3D, images réalistes, vidéo de 14 secondes
- **Export** : PDF à taille réelle avec fond perdu et traits de coupe, ou tout en un `.zip`
- **Projet** : un seul fichier à enregistrer et à rouvrir sur un autre appareil

## Utilisation

Ouvrir `index.html` dans un navigateur récent, ou la version en ligne une fois GitHub Pages activé.

## Mettre en ligne avec GitHub Pages

1. Dans le dépôt : **Settings**, puis **Pages**
2. **Source** : Deploy from a branch
3. **Branch** : `main`, dossier `/ (root)`, puis **Save**

L'adresse du site s'affiche sur cette même page au bout de quelques minutes.

## À savoir

- Les images et le morceau restent dans le navigateur. Ils ne sont envoyés nulle part.
- Les PDF sont en RVB. Pour une impression en CMJN, il faut les convertir avec le profil de l'imprimeur.
- Les cotes varient d'un imprimeur à l'autre : comparer avec son gabarit, qu'on peut poser en calque dans Format.
- Les polices viennent de Google Fonts. Pour lire un gabarit PDF, la page charge pdf.js depuis cdnjs. Ces deux éléments demandent une connexion internet.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'application : page, styles et code |
| `manifest.webmanifest` | Nom et icônes pour l'ajout à l'écran d'accueil |
| `icons/` | Icônes de l'application |
| `logo/` | Logo en SVG et PNG |
