# Authentication/Authorization

## Endpoints that require authentication
* Require current user to be logged in

## Endpoints that require authorization
* Require current user to have proper authorization

## Get current user
* Require authentication: False
* `GET /users/current`

## User Sign Up
* Require authentication: False
* `POST /users`

## User Log In
* Require authentication: False
* `POST /users/login`

## User Log Out
* Require authentication: False
* `DELETE /users/`

# Foods

## Read all foods owned by current user
* Require authentication: True
* `GET /foods/current`

## Read details of a food with foodId
* Require authentication: False
* `GET /foods/:foodId`

## Update/Edit details of a food with foodId
* Require authentication: True
* `PUT /foods/:foodId`

## Delete a food with foodId
* Require authentication: True
* `DELETE /foods/:foodId`

## Read all foods
* Require authentication: False
* `GET /foods`

## Create a food
* Require authentication: True
* `POST /foods`


# Ingredients

## Create ingredient for a food with foodId
* Require authentication: True
* `POST /foods/:foodId/ingredients/:ingredientId`

## Update ingredient info in a food with foodId/ingredientId
* Require authentication: True
* `PUT /foods/:foodId/ingredients/:ingredientId`

## Delete ingredient in a food with foodId/ingredientId
* Require authentication: True
* `DELETE /foods/:foodId/ingredients/:ingredientId`

## Read ingredients for a food with foodId
* Require authentication: False
* `GET /foods/:foodId/ingredients`

## Read details of an ingredient with ingredientId
* Require authentication: False
* `GET /ingredients/:ingredientId`

## Update details of an ingredient with ingredientId
* Require authentication: True
* `PUT /ingredients/:ingredientId`

## Delete an ingredient with ingredientId
* Require authentication: True
* `DELETE /ingredients/:ingredientId`

## Read all ingredients
* Require authentication: False
* `GET /ingredients`

## Create new ingredient
* Require authentication: True
* `POST /ingredients`