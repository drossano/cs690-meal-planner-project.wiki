The UI will be built into the console using [Spectre.Console](https://spectreconsole.net/) Library as well as prompting the user to enter text. An example of a menu is shown below. The user will use the arrow keys on their keyboard to select the option that they'd like to execute.
```
Select an option:
>Meal Plan
 Shopping List
 Ingredients
 Recipes
 Exit
```
Users will be asked to enter text for things such as recipe or ingredient names. If they changed their mind and would like to return to the previous menu they can type "quit."
```
Enter the ingredient that you would like to add or enter "quit" to return to the previous menu: |
```
Spectre.Console is also capable of displaying tables. One similar to the markdown table below will be used to display the meal plan
| Meal | Sunday | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday |
|--------|--------|--------|--------|--------| --------|--------| --------|
| Breakfast |
| Lunch | 
| Dinner |
