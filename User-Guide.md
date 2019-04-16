# Overview

Below you'll find a user guide to how every page works. A guide to how it works in the code behind can be found.

## Home page
At the top of the screen is a series of tabs, which allow the user to swap pages easily. On mobile pages can also be swiped through by swiping the bottom of the screen for easy use.

Below this is a horizontal scroll of the user's favourite recipes and a random selection of recipes below this. The favourite section is loaded with template data until a user saves a recipe.

At the bottom is a series of graphical buttons which change to each of the four pages (search by ingredients, search by recipes, search by image and favourite).

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/HomePage.JPG" width="300">

## Search by ingredients
On this page an input box is displayed which allows the user to enter an ingredient to search with. More ingredients can be added by selecting the "ADD" button and a row can be deleted with the "DEL" button (deletes the last row). Once search is pressed then a list of recipes will be returned. (Described further down as similar for each page)

If invalid entries are entered on any of the three search pages then a blank page will be loaded with an error message.

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/SearchByIngredients.JPG" width="300">

## Search by recipe
Presented is four options which are described below. 
* Recipe name - name of the recipe to search with. (Required) 
* Diet - e.g vegan, vegetarian (optional and only one allowed) 
* Exclude ingredients - ingredients must be separated by a comma if multiple.
* Exclude intolerances - must be separated by a comma if multiple.
Once search is pressed then a list of recipes will be returned.

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/SearchByRecipe.JPG" width="300">

## Search by image
The user has the option to select how many ingredients they have up to 10, and then can take a picture of the ingredients. 
**Please note:** Results can vary, usually less ingredients work best and make sure to use a clear background and space our ingredients. More information in the development process section.

Once a picture is taken and the user is happy, they can select search which will scan the image and try to find ingredients while will then display a list of recipes with there found ingredients. 

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/SearchByImage.JPG" width="300">

## Favourites
Once a favourite has been added they will be displayed here for again. If the user selects a list item they are brought to the recipe information page and a recipe can be removed with the "Del" button. 

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/Favourites.JPG" width="300">

## Recipe list display
For each of the search pages the recipes list display is similar with just the information below the title changed. The user can click on a specific recipe to find out more information or add to favorites by selecting the "add" button. This displays a success alert if added. 

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/SearchByIngredientsResults.JPG" width="300">

## Recipe information page
If navigated to from any page the selected recipe information is loaded. At the top is the recipe image in full scale. Below this is the title then a list of useful information about the recipe for different types of people. Below this is the detailed recipe instructions and the ingredients used with their amounts.

<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/RecipeInformationTop.JPG" width="300">
<br>
<img src="https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/blob/master/Images/RecipeInformationBottom.JPG" width="300">