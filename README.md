# Site ATEMI Mont d’Or — version 7.27

Site statique officiel de l’association ATEMI Mont d’Or, conçu pour une publication directe sur GitHub Pages ou tout autre hébergement statique.

## Version livrée

- Version : **7.27**
- Build : **20260806-191500**
- Date : **6 août 2026 à 19 h 15**
- Base : version 7.26 complète vérifiée

## Évolution principale de cette version

La version 7.27 améliore le design global sans modifier les contenus ni l’architecture fonctionnelle :

- palette plus profonde et plus cohérente avec l’identité martiale du club ;
- en-tête translucide plus lisible et navigation mieux hiérarchisée ;
- boutons, cartes, sous-menus et encarts visuellement modernisés ;
- meilleure respiration typographique et espacements plus réguliers ;
- pages intérieures, fil d’Ariane et pied de page harmonisés ;
- effets de survol plus sobres et plus homogènes ;
- optimisation du rendu sur tablette et smartphone ;
- maintien de l’accessibilité clavier et du mode de réduction des animations.

## Déploiement GitHub Pages

Tous les fichiers du ZIP doivent être extraits puis téléversés **à la racine de la branche `main`** du dépôt `atemimontdor`.

Configuration attendue :

- Source : `Deploy from a branch`
- Branche : `main`
- Dossier : `/(root)`

Après publication, contrôler :

1. `build-info.json` doit indiquer la version 7.27.
2. La mention fixe « ATEMI v7.27 » doit apparaître en bas à droite.
3. La mention « Version publique ATEMI v7.27 » doit être visible dans le pied de page.
4. Le filigrane des pratiquants doit rester visible sur la page d’accueil.

## Fonctionnalités principales

- Navigation responsive avec menus « Cours » et « Ateliers & stages » séparés.
- Présentation des disciplines, enseignants, dojo, lignée et association.
- Horaires, cotisations, pré-inscription et cours d’essai.
- Calendrier et grands rendez-vous 2026–2027.
- Galerie avec agrandissement des médias.
- Ressources : vidéos, lettres des professeurs, lexique et presse.
- Fil d’Ariane et page 404.
- Chemins relatifs compatibles avec GitHub Pages et tout hébergement statique.
- Versionnement anti-cache des fichiers CSS, JavaScript et médias référencés.

## Fichiers de référence

- `index.html` : page d’accueil.
- `styles.css`, `responsive.css`, `animations.css` : présentation.
- `menu.js`, `script.js`, `gallery.js`, `calendar.js`, `library.js`, `preinscription.js` : comportements.
- `build-info.json` : version et identifiant du build publié.
- `asset-manifest.json` : inventaire et empreintes des ressources.
- `generation-report.md` : contrôles exécutés avant livraison.
- `CHANGELOG.md`, `ROADMAP.md`, `CONTRIBUTING.md` : suivi et maintenance.

## Maintenance obligatoire à chaque version

Mettre à jour ensemble le README, le journal des versions, le fichier de build, le badge de version, les identifiants anti-cache et le rapport de génération. La FAQ doit rester cohérente avec les contenus du site.
