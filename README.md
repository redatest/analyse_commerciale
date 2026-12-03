# Analyse commerciale — Wilaya de Guelma

Application statique d'analyse des créances par commune. Les fichiers sélectionnés dans l'interface sont traités localement dans le navigateur et ne sont pas téléversés par l'application. Attention : le CSV de référence est actuellement présent dans ce dépôt public ; il est donc accessible au téléchargement tant qu'il y reste.

## Mise en service

1. Ouvrir l'application GitHub Pages.
2. Charger le fichier **PorteFeuilles(2).csv** dans le premier champ.
3. Charger **code commune agence guelma.xlsx** dans le second champ.
4. Contrôler le nombre de lignes sans correspondance affiché sous le tableau.

Le rapprochement géographique utilise les cinq premiers chiffres de **Référence Lieux**. Exemple : `244032500010108` donne le code source `24403`, associé à **Bouati Mahmoud** (code communal GeoJSON `2403`). Ce code source est rapproché de la colonne **CODE COMMUNE** du classeur, puis le libellé **LIBELLE** est associé au nom de la commune du référentiel GeoJSON (wilaya 24). La colonne **CODE AGENCE** n'est pas utilisée comme clé géographique : elle constitue une deuxième dimension d'analyse. Le code agence du classeur est associé au code commune source afin de ventiler les montants, débiteurs et créances par agence. Les lignes sans référence ou sans code de correspondance sont conservées dans le diagnostic des non-rapprochés, au lieu d'être supprimées silencieusement. Le classeur doit exposer les colonnes `CODE COMMUNE`, `LIBELLE` et `CODE AGENCE`. Les libellés hors des 34 communes de Guelma sont exclus du rapprochement et signalés dans le contrôle qualité.

## Structure du portefeuille CSV

Le fichier de référence **PorteFeuilles(2).csv** utilise les colonnes suivantes :

| Champ | Utilisation |
|---|---|
| `Numero Client` | Identifiant du débiteur |
| `Intitulé Client` | Nom ou raison sociale |
| `Référence Lieux` | Les cinq premiers chiffres identifient le code commune source |
| `Adresse lieux` | Adresse conservée pour le diagnostic des anomalies |
| `Nombre Creance` | Nombre de créances déclaré sur la ligne |
| `Montant (en DA)` | Montant de la ligne en dinars |

Le lecteur interprète les champs CSV entre guillemets et accepte les formats décimaux avec point ou virgule.

## Fonctions

- Indicateurs distincts : montant total du CSV, montant rapproché, montant non rapproché, débiteurs rapprochés, nombre de créances et montant moyen par débiteur rapproché.
- Agrégation communale : nombre de débiteurs, créances, montant et part du montant rapproché.
- Agrégation par agence (`CODE AGENCE`) : montant, nombre de créances, débiteurs distincts, communes couvertes et part du portefeuille.
- Carte de Guelma agrandie sur toute la largeur, avec les 34 polygones des communes, frontières visibles, couleurs distinctes par agence, cercles proportionnels au montant, légende et filtre agence.
- Classements des dix communes et des dix agences par montant.
- Recherche, tri, filtre par commune ou agence, et exports CSV séparés pour les agrégats communaux et ceux des agences.
- Dans le détail d'une commune sélectionnée : deux classements Top 100 (par montant et par nombre de créances), chacun avec son propre export Excel au format `.xls`.

## Contrôle du jeu de référence

La validation automatique confirme 84 520 lignes CSV, 38 codes commune source rapprochés vers les 34 communes de Guelma, 5 codes agence distincts et un taux de rapprochement de 100 % sur le fichier de référence et le classeur fournis. Le contrôle vérifie explicitement que `24403` correspond à Bouati Mahmoud (`2403`). Trois lignes du classeur ne correspondent pas au référentiel des 34 communes et sont écartées.

## Confidentialité et limites

- **Attention confidentialité :** `PorteFeuilles(2).csv` est actuellement présent à la racine du dépôt. Le dépôt étant public, ce fichier est téléchargeable par toute personne ayant accès au dépôt, indépendamment du traitement local dans le navigateur. Ne pas conserver de données nominatives ou commerciales dans un dépôt public.
- Lorsqu'un fichier CSV est sélectionné dans l'application, il est analysé dans la mémoire du navigateur uniquement ; cela ne protège pas un fichier déjà publié dans le dépôt.
- La bibliothèque SheetJS est chargée depuis jsDelivr pour lire le classeur Excel ; une connexion Internet est donc nécessaire pour cette lecture.
- Les montants non rapprochés sont isolés : ils ne sont pas intégrés aux agrégats communaux, mais restent inclus dans le total du portefeuille. Le contrôle qualité indique les lignes rapprochées/non rapprochées et les montants correspondants.
- Deux exports sont disponibles : les agrégats communaux (en respectant les filtres actifs) et le détail des créances non rapprochées, avec leurs références et adresses pour faciliter le contrôle.
- Le référentiel géographique principal provient directement de [redatest/algeria-geo](https://github.com/redatest/algeria-geo) : `data/communes.json` fournit les 34 communes de Guelma (codes, noms français/arabe et coordonnées), et `data/maps/algeria-69.geojson` fournit le contour GeoJSON de la wilaya 24. Ces données sont intégrées localement dans `guelma-geo.json` pour éviter une dépendance réseau à l'exécution. Le contour de la wilaya est superposé à la carte. Le fichier `guelma-communes.geojson` conserve les limites polygonales détaillées des 34 communes, absentes du référentiel `algeria-geo` au niveau communal ; il provient de [dz-geodata](https://github.com/AbdeldjalilChougui/dz-geodata), dérivé d'OpenStreetMap et distribué sous licence ODbL. Les polygones communaux sont colorés par agence ; si une commune est associée à plusieurs agences, elle est indiquée en gris.

## Publication

Dans **Settings → Pages**, sélectionner **GitHub Actions** comme source de publication. Le workflow `.github/workflows/pages.yml` publie automatiquement le contenu statique à chaque mise à jour de `main`. Si l'étape `Configure Pages` échoue avec une erreur de configuration, activer d'abord GitHub Pages dans les paramètres du dépôt, puis relancer le workflow.
