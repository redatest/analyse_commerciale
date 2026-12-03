# Analyse commerciale — Wilaya de Guelma

Application statique d'analyse des créances par commune. Les données du portefeuille sont lues localement dans le navigateur : aucun fichier client ni montant n'est transmis à un serveur ou stocké dans ce dépôt.

## Mise en service

1. Ouvrir l'application GitHub Pages.
2. Charger le fichier **PorteFeuilles(2).csv** dans le premier champ.
3. Charger **code commune agence guelma.xlsx** dans le second champ.
4. Contrôler le nombre de lignes sans correspondance affiché sous le tableau.

Le rapprochement utilise les quatre premiers chiffres de **Référence Lieux** comme code agence, puis la table de correspondance pour retrouver le code commune géographique du référentiel Guelma (wilaya 24). Si les en-têtes du classeur diffèrent des intitulés usuels « code agence » et « code commune », l'application signale les colonnes détectées plutôt que d'effectuer une jointure incertaine.

## Fonctions

- Indicateurs : montant total, clients distincts, nombre de lignes de créance et montant moyen par client.
- Agrégation communale : nombre de clients, créances, montant et part du total.
- Carte schématique par coordonnées des chefs-lieux, avec cercles proportionnels au montant. **Ce n'est pas une carte de limites administratives communales.**
- Classement des dix communes les plus importantes.
- Recherche, tri, filtre par commune et export CSV des agrégats.

## Confidentialité et limites

- Le CSV de portefeuille n'est pas inclus dans le dépôt.
- Les fichiers sont analysés dans la mémoire du navigateur uniquement.
- La bibliothèque SheetJS est chargée depuis jsDelivr pour lire le classeur Excel ; une connexion Internet est donc nécessaire pour cette lecture.
- Les montants non appariés sont exclus des agrégats communaux et signalés dans le contrôle qualité.
- Les données géographiques communales proviennent de [redatest/algeria-geo](https://github.com/redatest/algeria-geo), wilaya 24.

## Publication

Dans **Settings → Pages**, sélectionner **GitHub Actions** comme source de publication. Le workflow `.github/workflows/pages.yml` publie automatiquement le contenu statique à chaque mise à jour de `main`.
