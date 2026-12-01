# NextBuy : comportements d'achat

Projet Data réalisé en trio pendant la première année du Bachelor Informatique à Epitech Nancy.

## Présentation

Analyse de commandes clients. Ce dépôt contient **mon notebook** : nettoyage, analyses et premier modèle.

## Problématique

Quels produits sont rachetés, quand les clients commandent-ils et comment leurs paniers sont-ils composés ?

## Objectif

Préparer les données, répondre à des questions métier et essayer un premier modèle de classification.

## Fonctionnalités

- Nettoyage des fichiers de produits, de rayons, de départements et de commandes ;
- contrôle des heures et des jours de commande ;
- produits et rayons les plus rachetés ;
- répartition des commandes par heure et par jour ;
- taille des paniers : moyenne d'environ 10 produits, médiane de 8 ;
- régression logistique proposant des produits à mettre en promotion.

## Technologies

Python, pandas, Matplotlib, scikit-learn, Jupyter.

## Architecture

```text
fichiers CSV  →  nettoyage  →  agrégations et graphiques  →  modèle
```

## Mon rôle

J'ai écrit le notebook présent ici. Mes coéquipiers ont travaillé sur d'autres analyses, des modèles et un tableau de bord, qui ne sont pas inclus.

## Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| Valeurs incohérentes | Suppression des heures supérieures à 23 et des jours supérieurs à 6 |
| Taux de réachat peu fiables sur de petits volumes | Seuil minimal de ventes avant de classer les produits |
| Plusieurs tables à croiser | Jointures et agrégations avec pandas |

## Limites connues

- **Le modèle n'est pas exploitable** : la cible `promo_product` est calculée à partir de `daily_sales`, qui sert aussi de variable d'entrée. Son score ne mesure donc rien d'utile.
- Plusieurs cellules de graphiques sont désactivées (mises entre guillemets).
- Le notebook garde des traces de travail et peut demander des corrections pour s'exécuter d'un bout à l'autre. Par exemple, `fillna(..., inplace=True)` ne renvoie rien, alors que son résultat est réutilisé.
- Les sorties ont été effacées dans cette copie.

## Installation

```bash
pip install pandas matplotlib scikit-learn jupyter
```

Les fichiers de données (`products.csv`, `aisles.csv`, `departments.csv`, `orders.csv`, `order_products.csv`) **ne sont pas inclus**.

## Utilisation

Placez les fichiers à côté du notebook, puis :

```bash
jupyter notebook nextbuy_analyse.ipynb
```

## Perspectives d'amélioration

- Prédire le réachat (`reordered`) avec des variables connues avant la commande ;
- corriger les cellules pour une exécution complète ;
- réactiver et commenter les graphiques.
