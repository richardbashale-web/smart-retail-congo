# Smart Retail Congo

## Présentation

Ce projet rassemble et prépare les données de ventes de plusieurs magasins Smart Retail Congo. Il transforme des historiques de ventes séparés en un jeu de données consolidé, le nettoie, construit des tables destinées à l'analyse, puis prévoit leur chargement dans une base de données PostgreSQL.

Le traitement est organisé en trois étapes : **Bronze**, **Silver** et **Gold**. Les étapes sont décrites dans des notebooks afin de pouvoir suivre le travail et examiner les résultats intermédiaires.

## Données utilisées

Les données d'origine se trouvent dans le dossier `data/historiques`. Elles proviennent des historiques de douze mois des magasins de Gombe, Lemba, Limete et Matete.

Chaque fichier contient des informations de vente telles que le magasin, le ticket, la date et l'heure, le produit, la catégorie, la quantité, le prix, le paiement, le vendeur, le client et le montant. Certaines informations, notamment l'identifiant du client, peuvent être absentes.

## Étapes du projet

### 1. Importation et consolidation — Bronze

Le notebook `notebooks/importation.ipynb` lit les quatre historiques, les rassemble dans un même tableau et enregistre le résultat dans `data/dataset/bronze/smart_retail_congo_bronze.csv`.

Cette première version constitue la base consolidée du projet. Elle conserve les lignes provenant des fichiers sources et sert d'entrée à l'étape de préparation.

### 2. Préparation et nettoyage — Silver

Le notebook `notebooks/traitement.ipynb` reprend le fichier Bronze. Il supprime les lignes en double et prépare les informations de date et d'heure pour qu'elles soient interprétées comme telles.

Le résultat est enregistré dans `data/dataset/silver/df_silver.csv`. Ce fichier reste séparé par des points-virgules ; il faut donc que sa lecture respecte ce format pour que chaque champ apparaisse dans sa propre colonne.

### 3. Modélisation et exports — Gold

Le notebook `notebooks/structure.ipynb` utilise les données Silver pour préparer trois tables d'analyse :

- **Magasins** : une ligne par magasin.
- **Produits** : les identifiants, noms et catégories des produits, sans l'entrée de référence provisoire `P999`.
- **Ventes** : les lignes de vente détaillées provenant du jeu Silver.

Le notebook vérifie également que les magasins et les produits des ventes sont représentés dans les tables correspondantes. Les résultats sont exportés dans `data/dataset/gold`, sous forme de fichiers distincts pour les magasins, les produits et les ventes.

### 4. Chargement dans PostgreSQL

La dernière partie du notebook de structure prépare une connexion à une base PostgreSQL locale nommée `smart_retail_congo`, puis charge les tables d'analyse dans la base.

Pour cette étape, le serveur PostgreSQL doit être démarré, la base et le compte doivent exister, et le mot de passe fourni doit être correct. Les règles de chargement des tables diffèrent selon la table ; avant de relancer cette étape, il faut vérifier si des tables ou des données existent déjà afin d'éviter un refus de création ou l'ajout de lignes en double.

## Organisation des fichiers

- `notebooks/` contient les notebooks d'importation, de préparation et de structuration.
- `data/historiques/` contient les quatre fichiers d'origine.
- `data/dataset/bronze/` contient les données consolidées avant nettoyage.
- `data/dataset/silver/` contient les données préparées.
- `data/dataset/gold/` contient les tables prêtes pour l'analyse et le chargement.
- `data/exports/` est prévu pour les exports complémentaires.
- `data/references/` est prévu pour les données de référence.

## Ordre de travail

Exécuter les notebooks dans cet ordre : importation, traitement, puis structure. Chaque étape dépend du fichier produit par la précédente. Le chargement PostgreSQL vient après la création des tables Gold.

## Point d'attention PostgreSQL

Une erreur `UnicodeDecodeError` a été rencontrée au moment de l'ouverture de la connexion. Elle signifie que le pilote Python n'a pas réussi à lire correctement un message renvoyé par PostgreSQL ; elle ne révèle pas à elle seule si la cause est un identifiant incorrect, une base absente ou un autre problème de configuration. Les journaux du serveur PostgreSQL sont à consulter pour obtenir le message d'erreur d'origine.
