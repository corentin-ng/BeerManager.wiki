# Bienvenu sur le wiki du projet BeerManager


## Fonctionnalités prévues

* Gestion de recette
* Gestion des brassins
* Calcul des dosages
* Gestion de cave

## Technologies
* SQLite
* XML
* IHM

## Modèle des données

Beer(#id, name, _beer_type_)

BeerType(#id, name)

Recipe(#id, name)

RecipeIngredient(#id, quantity, _recipe_, _ingredient_)

Ingredient(#id, type, _ingredient_type_)

IngredientType(#id, name)

Cave(#id, quantity, _beer_id_)





## Interface Homme-Machine

