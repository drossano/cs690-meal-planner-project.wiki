The UI will be built into the console using [Spectre.Console](https://spectreconsole.net/) Library as well as prompting the user to enter text. An example of a menu is shown below. The user will use the arrow keys on their keyboard to select the option that they'd like to execute.
# Main Menu
When the program is started the user will be presented with a main menu with several options.
```
Select an option:
>Meal Plan
 Shopping List
 Ingredients
 Recipes
 Exit
```
# Meal Plan
The current meal plan will be displayed as a table with some options below it.
| Meal | Sunday | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday |
|--------|--------|--------|--------|--------| --------|--------| --------|
| Breakfast |
| Lunch | 
| Dinner |
```
Select an option:
>Edit Meal Plan
 Clear Meal Plan
 Exit
```
## Edit Meal Plan
The user will be prompted to select the day and then the meal that they would like to edit
```
Select a day
>Sunday
 Monday
 Tuesday
 Wednesday
 Thursday
 Friday
 Saturday
 Exit
```
```
Select a meal:
>Breakfast
 Lunch
 Dinner
 Exit
```
Once a meal is selected the that meal's dishes will be displayed and the user can choose whether to add a dish to that meal or remove a dish from that meal.
```
Breakfast
The current dishes for this meal are:
-Cereal
-Coffee

>Add a Dish
 Remove a Dish
 Exit
```
When adding a dish the user can select a dish to add from a list of their recipes.
```
Select the dish that you would like to add:
>Cereal
 Coffee
 Scrambled Eggs
 Pancakes
 
 Exit
```
When removing a meal the user will be prompted to select the meal that they would like to remove from a list.
```
Select the meal that you would like to remove:
>Cereal
 Coffee

Exit
```
Once the user adds or selects a meal they will be prompted if they would like to continue editing that meal, edit a different meal for the current day, edit a different day, or quit.
```
Select an option
>Continue editing this meal
 Edit another meal on CURRENT DAY
 Edit a different day
 Exit
```
## Clear Meal Plan
A confirmation prompt will appear.
```
Please confirm that you would like to clear your meal plan:
>No
 Yes
```
# Shopping List
A list of ingredients needed for the meal plan that aren't in the current ingredients list will be displayed.

```
Shopping List
-Eggs
-Coffee
-Milk
-Chicken
-Broccoli

>Exit
```
# Ingredients
The user's current ingredients will be displayed alongside some optiions.
```
Ingredients
-Butter
-Potatoes
-Steak

>Add an ingredient
 Remove an ingredient
 Exit
```
## Add an Ingredient
The user can enter a new ingredient via a text prompt. Once entered the Ingredients menu will be displayed with the new ingredient reflected.
```
Enter the ingredient that you would like to add or enter "quit" to return to the previous menu: |
```
## Remove an ingredient
The user can select an ingredient to remove from the list. Once selected the Ingredients menu will be displayed with the removed reflected.
```
Select the ingredient that you would like to remove:
>Butter
 Potatoes
 Steak

 Exit
```
# Recipes
The user's current recipe list will be displayed alongside some options:
```
Recipes
-Scrambled Eggs
-Pancakes
-Steak

>Add a Recipe
 Edit a Recipe
 Remove a Recipe
 Exit
```
## Add a Recipe
The user will be prompted to enter the name of the new recipe via text prompt.
```
Enter the name of the recipe that you would like to add or enter "quit" to return to the previous menu: |
```
They will then be prompted to enter ingredients, looping until they enter quit. They will then return to the Recipes menu.
```
Enter the ingredient that you would like to add to the recipe. Enter "quit" when you are finished: |
```
## Edit a Recipe
The user will be prompted to select the recipe that they would like to edit.
```
Select the recipe that you would like to edit:
>Scrambled Eggs
 Pancakes
 Steak

 Exit
```
Next that recipe's ingredients will be displayed with some options.
```
Scrambled Eggs
-Eggs
-Butter

>Add an Ingredient
 Remove an Ingredient
 Exit
```
The workflow will then resemble that for adding ingredients to a new recipe or removing ingredients from the ingredients list.
## Remove a Recipe
The user will be prompted to select the recipe that they would like to remove
```
Select the recipe that you would like to remove:
>Scrambled Eggs
 Pancakes
 Steak

 Exit
```
Once selected the user will be asked to confirm their action similar to clearing the meal plan.
