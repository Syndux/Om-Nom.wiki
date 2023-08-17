# Authentication/Authorization

## User Sign Up

-   As an unregistered and unauthorized user, I want to create a new account on the website.
-   When I'm on the `/users` page:
    -   I should be able to fill out a registration form with my email, username, and password.
    -   After successfully submitting the form, the website should create a new account for me.
    -   I should receive a confirmation message indicating that my account has been successfully created.
    -   So that I can join the community and start using the website's features.
-   When I provide invalid information in the registration form:
    -   The website should inform me about the errors I made (e.g., duplicate username or invalid email format).
    -   The form should be repopulated with my valid entries (except my password) so that I can correct any mistakes and retry registration.

## User Log In

-   As a registered and unauthorized user, I want to log in to my account.
-   When I'm on the `/users/login` page:
    -   I should be able to enter my email/username and password in the designated form.
    -   Upon successful submission of the form, the website should authenticate me and grant access to my account.
    -   So that I can use the website's functionality seamlessly.
-   When I enter incorrect login credentials:
    -   I expect the website to inform me that my credentials are invalid and allow me to retry.
    -   The form should retain my valid entries (except my password) to save time when reattempting login.

## User Log Out

-   As a logged-in user, I want to log out of my account securely.
-   When I'm logged in and navigate to the `/users/` endpoint:
    -   I should be able to click a "Log Out" button to end my session and log me out of the website.
    -   After logging out, I should be redirected to the login page or a homepage.
    -   This ensures that my account remains secure and prevents unauthorized access.

# Meals - CRUD

## Create a Meal
-   As a logged-in user, I want to create a new meal.
-   When I'm on the `/meals` page:
    -   I should be able to provide details such as the meal name, description, and preparation instructions in a clear form.
    -   Upon successfully creating the meal, the website should notify me of the success and potentially redirect me to the meal's details page.
    -   This allows me to share my meal creations with others.

## Read All Meals
-   As a user of the website, I want to browse through all available meals.
-   When I visit the `/meals` page:
    -   I should see a list of all meals available on the website, with each meal's name and a brief description displayed.
    -   This helps me explore the variety of meals offered on the platform.

## Read All Meals Owned by Current User
-   As a logged-in user, I want to see a list of meals that I've created.
-   When I navigate to the `/meals/current` page:
    -   I expect to see a list of meals that I own, including their names and descriptions.
    -   This allows me to quickly access and manage my created meals.

### Read Details of a Meal with mealId
-   As a user of the website, I want to view the details of a specific meal.
-   When I visit the `/meals/:mealId` page:
    -   I should see comprehensive details about the meal, including its name, description, preparation instructions, and possibly an image.
    -   This helps me learn more about the meal before deciding to try it out.

## Edit Details of a Meal with mealId
-   As a logged-in user, I want to edit the details of a meal I've created.
-   When I'm on the `/meals/:mealId` page:
    -   I should be able to modify the existing details of the meal, such as its name, description, or preparation instructions.
    -   After successfully updating the meal, I should receive confirmation and potentially be redirected to the meal's updated details page.
    -   This enables me to keep my meal information up to date.

### Delete a Meal with mealId
-   As a logged-in user, I want to delete a meal I no longer want to keep.
-   When I'm on the `/meals/:mealId` page:
    -   I should see a "Delete" button that, when clicked, prompts me to confirm the deletion.
    -   Upon confirming, the website should delete the meal and notify me of the success, potentially redirecting me to a relevant page.
    -   This helps me manage and remove meals I no longer need.

# Ingredients - CRUD

## Create Ingredients
-   As a logged-in user, I want to add new ingredients to the website's database.
-   When I'm on the `/ingredients` page:
    -   I should be able to input details such as the ingredient's name, category, and any relevant notes.
    -   After successfully adding an ingredient, the website should confirm the addition and potentially redirect me to an ingredient list.

## Add Ingredients to a Meal with mealId
-   As a logged-in user, I want to add ingredients to a specific meal.
-   When I'm on the `/meal/:mealId/ingredients` page:
    -   I should be able to select ingredients from a list to add to the meal.
    -   After successfully adding ingredients, the website should notify me of the success and potentially redirect me back to the meal's details.

## Read Ingredients
-   As a user of the website, I want to browse through a list of available ingredients.
-   When I visit the `/ingredients` page:
    -   I expect to see a list of ingredients with their names and categories displayed.
    -   This helps me explore the range of ingredients available on the platform.

## Read Ingredients for a Meal with mealId
-   As a user of the website, I want to view the ingredients used in a specific meal.
-   When I visit the `/meal/:mealId/ingredients` page:
    -   I should see a list of ingredients that are used in the specified meal, along with their details.
    -   This helps me understand the components of the meal and its nutritional information.

## Update Ingredient Info with ingredientId
-   As a logged-in user, I want to edit the details of an ingredient.
-   When I'm on the `/ingredient/:ingredientId` page:
    -   I should be able to modify the existing details of the ingredient, such as its name, category, or notes.
    -   Upon successfully updating the ingredient, the website should confirm the update and potentially redirect me to the ingredient's details.

## Delete Ingredient in a Meal with mealId/ingredientId
-   As a logged-in user, I want to remove an ingredient from a specific meal.
-   When I'm on the `/meal/:mealId/ingredient/:ingredientId` page:
    -   I should see a "Remove" button that, when clicked, prompts me to confirm the removal.
    -   After confirming, the website should remove the ingredient from the meal and notify me of the success.
    -   This allows me to adjust the ingredients of a meal according to my preferences.