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

# Meals

## Create a meal
* Require authentication: True
* `POST /meals`

## Read all meals
* Require authentication: False
* `GET /meals`

## Read all meals owned by current user
* Require authentication: True
* `GET /meals/current`

## Read details of a meal with mealId
* Require authentication: False
* `GET /meals/:mealId`

## Edit details of a meal with mealId
* Require authentication: True
* `PUT /meals/:mealId`

## Delete a meal with mealId
* Require authentication: True
* `DELETE /meals/:mealId`


# Ingredients

## Create ingredients - TBD
* Require authentication: True
* `POST /ingredients`

## Create ingredients for a meal with mealId
* Require authentication: True
* `POST /meals/:mealId/ingredients/:ingredientId`

## Read ingredients for a meal with mealId
* Require authentication: False
* `GET /meals/:mealId/ingredients`

## Read all ingredients
* Require authentication: False
* `GET /ingredients`

## Read details of an ingredient with ingredientId
* Require authentication: False
* `GET /ingredients/:ingredientId`

## Update ingredient info in a meal with mealId/ingredientId
* Require authentication: True
* `POST /ingredients/:ingredientId`

## Delete ingredient in a meal with mealId/ingredientId
* Require authentication: True
* `DELETE /meals/:mealId/ingredients/:ingredientId`