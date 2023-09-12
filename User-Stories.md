# Authentication/Authorization

## User Sign Up
-   As an unregistered and unauthorized user, I want to create a new account on the website.
	-   When I'm on the `/signup` page:
	    -   I should be able to fill out a registration form with my email, username, and password.
	    -   After successfully submitting the form, the website should create a new account for me.
	    -   I should receive a confirmation message indicating that my account has been successfully created.
	    -   So that I can join the community and start using the website's features.
	-   When I provide invalid information in the registration form:
	    -   The website should inform me about the errors I made (duplicate username or invalid email format).
	    -   The form should be repopulated with my valid entries (except my password) so that I can correct any mistakes and retry registration.

## User Log In
-   As a registered and unauthorized user, I want to log in to my account.
	-   When I'm on the `/login` page:
	    -   I should be able to enter my email/username and password in the designated form.
	    -   Upon successful submission of the form, the website should authenticate me and grant access to my account.
	    -   So that I can use the website's functionality seamlessly.
	-   When I enter incorrect login credentials:
	    -   I expect the website to inform me that my credentials are invalid and allow me to retry.
	    -   The form should retain my valid entries (except my password) to save time when reattempting login.

## User Log Out
-   As a logged-in user, I want to log out of my account securely.
	-   When I'm logged in:
	    -   I should be able to click a "Log Out" button to end my session and log me out of the website.
	    -   After logging out, I should be redirected to the login page or a homepage.
	    -   This ensures that my account remains secure and prevents unauthorized access.

# Foods - CRUD

## Create a Food
-   As a logged-in user, I want to create a new food.
	-   When I'm on the `/foods/new` page:
    -   I should be able to provide details such as the food name, description, cuisine, and image-url in a clear form.
    -   Upon successfully creating the food, the website should (maybe) notify me of the success and redirect me to the food's details page.
    -   This allows me to share my food creations with others.

## Read Foods
-   As a user of the website, I want to browse through all available foods.
	-   When I visit the `/foods` page:
	    -   I should see a list of all foods available on the website, with each food's name and a brief description displayed.
	    -   This helps me explore the variety of foods offered on the platform.

-   As a logged-in user, I want to see a list of foods that I've created.
	-   When I navigate to the `/foods/current` page:
	    -   I expect to see a list of foods that I own, including their names and descriptions.
	    -   This allows me to quickly access and manage my created foods.

-   As a user of the website, I want to view the details of a specific food.
	-   When I visit the `/foods/:foodId` page:
	    -   I should see details about the food, including its name, description, cuisine, and possibly an image.
	    -   This helps me learn more about the food.

## Edit Details of a Food
-   As a logged-in user, I want to edit the details of a food I've created.
	-   When I'm on the `/foods/:foodId/edit` page:
	    -   I should be able to modify the existing details of the food, such as its name, description, or preparation instructions.
	    -   After successfully updating the food, I should (maybe) receive confirmation and be redirected to the food's updated details page.
	    -   This enables me to keep my food information up to date.

## Delete a Food with foodId
-   As a logged-in user, I want to delete a food I no longer want to keep.
	-   When I'm on the `/foods/:foodId` or `/foods/:foodId/edit` page:
	    -   I should see a "Delete" button that, when clicked, prompts me to confirm the deletion.
	    -   Upon confirming, the website should delete the food and (maybe) notify me of the success and redirect me to a relevant page.
	    -   This helps me manage and remove foods I no longer need.

# Ingredients - CRUD

## Create Ingredients
-   As a logged-in user, I want to add new ingredients to the website's database.
	-   When I'm on the `/ingredients/new` page:
	    -   I should be able to input details such as the ingredient's name, category, and any relevant notes.
	    -   After successfully adding an ingredient, the website should (maybe) confirm the addition and redirect me to the ingredients list.

-   As a logged-in user, I want to add ingredients to a specific food.
	-   When I'm on the `/food/:foodId/edit` page:
	    -   I should be able to select ingredients from a list to add to the food.
	    -   After successfully adding ingredients, the website should (maybe) notify me of the success and redirect me back to the food's details.

## Read Ingredients
-   As a user of the website, I want to browse through a list of available ingredients.
	-   When I visit the `/ingredients` page:
	    -   I expect to see a list of ingredients with their names and (maybe) images displayed.
	    -   This helps me explore the range of ingredients available on the platform.

- As a user of the website, I want to view specific details of an ingredient.
	- When I visit the `/ingredients/:ingredientId` page:
		- I expect to see the ingredient's details.
		- This helps me learn more about the ingredient and its use.

-   As a user of the website, I want to view the ingredients used in a specific food.
	-   When I visit the `/food/:foodId/` page:
	    -   I should see a list of ingredients that are used in the specified food, along with their details.
	    -   This helps me understand the components of the food.

## Update Ingredient Info with ingredientId
-   As a logged-in user, I want to edit the details of an ingredient.
	-   When I'm on the `/ingredients/:ingredientId/edit` page:
	    -   I should be able to modify the existing details of the ingredient, such as its name, category, or notes.
	    -   Upon successfully updating the ingredient, the website should (maybe) confirm the update and redirect me to the ingredient's details.

## Delete Ingredient in a Food with foodId/ingredientId
-   As a logged-in user, I want to remove an ingredient from a specific food.
	-   When I'm on the `/food/:foodId/` or `/ingredients/:ingredientId/edit` page:
	    -   I should see a "Remove" button that, when clicked, prompts me to confirm the removal.
	    -   After confirming, the website should remove the ingredient from the food and (maybe) notify me of the success.
	    -   This allows me to adjust the ingredients of a food to my liking.