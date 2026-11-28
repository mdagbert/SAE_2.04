# Jean Xtreme (SAÉ S2.04)

Site e-commerce de jeans réalisé dans le cadre de notre première année de BUT Informatique.
Il comporte une partie client et une partie administrateur, protégées par une authentification.

> La démo en ligne n'est plus disponible. Voici des captures d'écran du site :

![Écran de connexion](authentification.png)
Page d'authentification sécurisée.

![Liste d'envies](liste-envie.png)
Liste d'envie et historique de l'utilisateur connecté.

![Graphiques administrateur](graphic.png)
graphique administrateur.

## Fonctionnalités

**Partie client**
- Catalogue de jeans filtrable selon plusieurs critères
- Déclinaisons des produits
- Liste d'envies (ajout, suppression, réorganisation, passage de commande)
- Historique des 6 derniers articles consultés
- Notes et commentaires
- Gestion des adresses
- Passage de commande

**Partie administrateur**
- Validation des commandes
- Graphiques sur les jeans (nombre de jeans par catégorie, ...)

## Technologies

Python · Flask · SQL

## Équipe

| Membre | Partie réalisée |
|---|---|
| CHEVRAND Ethan (référent) | Notes et commentaires |
| CUINET Martin | Liste d'envies et historique |
| DAGBERT Mathis | Déclinaisons |
| DE CASTRO--WAGNER Luca | Adresses |

## Installation

1. Récupérer le projet :
   ```bash
   git clone https://github.com/mdagbert/SAE_2.04.git
   cd SAE_2.04
   ```
2. Installer les dépendances :
   ```bash
   pip install flask
   ```
3. Lancer le site :
   ```bash
   flask run
   ```
4. Ouvrir http://127.0.0.1:5000 dans le navigateur.

