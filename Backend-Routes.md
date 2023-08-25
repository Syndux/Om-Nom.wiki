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

## **R** ead all meals owned by current user
* Require authentication: True
* `GET /meals/current`

## **R**ead details of a meal with mealId
* Require authentication: False
* `GET /meals/:mealId`

## **U**pdate/Edit details of a meal with mealId
* Require authentication: True
* `PUT /meals/:mealId`

## **D**elete a meal with mealId
* Require authentication: True
* `DELETE /meals/:mealId`

## **R**ead all meals
* Require authentication: False
* `GET /meals`

## **C**reate a meal
* Require authentication: True
* `POST /meals`


# Ingredients

## Create ingredient for a meal with mealId
* Require authentication: True
* `POST /meals/:mealId/ingredients/:ingredientId`

## Delete ingredient in a meal with mealId/ingredientId
* Require authentication: True
* `DELETE /meals/:mealId/ingredients/:ingredientId`

## Read ingredients for a meal with mealId
* Require authentication: False
* `GET /meals/:mealId/ingredients`

## Read details of an ingredient with ingredientId
* Require authentication: False
* `GET /ingredients/:ingredientId`

## Update ingredient info in a meal with mealId/ingredientId
* Require authentication: True
* `POST /ingredients/:ingredientId`

## Read all ingredients
* Require authentication: False
* `GET /ingredients`

## Create ingredients - TBD
* Require authentication: True
* `POST /ingredients`