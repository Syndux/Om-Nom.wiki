## Authentication/Authorization
### Endpoints that require authentication
* Require current user to be logged in

### Endpoints that require authorization
* Require current user to have proper authorization

### Get current user
* Require authentication: False
* `GET /users/current`

### User Sign Up
* Require authentication: False
* `POST /users`

### User Log In
* Require authentication: False
* `POST /users/login`

### User Log Out
* Require authentication: 
* `DELETE /users/`

## Meals - CRUD
* Create - Users can add new meals
* Read - Users can view existing meals
* Update - Users can make updates to meals
* Delete - Users can delete a meal

## Ingredients - CRUD
* Create - Users can add ingredients to meals
* Read - Users can view ingredients for meals
* Update - Users can make updates to ingredients
* Delete - Users can delete ingredients in a meal