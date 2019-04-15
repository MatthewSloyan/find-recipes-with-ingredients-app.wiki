Below is a guide to how the application works in the code behind.

### Home page
At the top there is two horizontal scroll views that display both the favourite recipes and random recipes. 
Favourite Recipes – Using the getListFromFile() method in the Utils class a list is returned from the saved JSON file of recipes. If the user hasn’t saved any favourites template recipes are loaded initially to improve style. 
Random Recipes – Using the GetSingleApiData generic method in the utils class which gets an object with a nested list of recipes.

Both above use the same method to display the list in the view to cut down redundant code. 
At the bottom is four buttons which changed the tabbed page by getting the parent page and setting the current page to the index of the child page selected. This created a nice seamless navigation scheme which worked out better than originally planned, as I thought to have four buttons along the top originally, but it would have created multiple nested pages to back out through to change pages.
### Search by Ingredients Page
One single entry boxed is displayed which can’t be removed. If the user selects the add button a new ingredient entry will be added at run time to the stacklayout. If the user selects delete it will remove the last child element. I tried ways of getting the specific index which didn’t work out, but it solves the issue of accidentally adding too many boxes. When the user hits search the child, elements are loop though to get each stacklayout that contains the entry box and buttons. The entry box is then instantiated to get the text value from it. If it’s not null E.g. blank (Error handling) then add to dynamic string which is passed into the URL. This URL and selection value of one (for ingredients) is passed to the SearchByIngredientsListView and then to the RecipesViewModel where it is instantiated (Described below in its own section).


### Search by Recipe Page
Displayed is four entry boxes with only the first being required. All values are received using the x:Name property at run time and parsed into a URL. For the exclude ingredients/Intolerances to include multiples you must add a "%2C+" to the URL which is the and operator. To achieve this, I have a method that checks for a comma and replaces it with the operator Replace function. I also strip out white space as a precaution. This URL and selection value of two (for recipes) is once again is passed to the SearchByIngredientsListView and then to the RecipesViewModel where it is instantiated (Described below in its own section).

### Search by Image Page
Displayed is some instructions for usability, along with a picker which is used to set the number of returned values from the Google Cloud Vision API. When the user takes a picture, it uses the Media Plugin installed which allows access to the device specific camera. (Implemented using docs) This picture is then displayed on the page using the source and is saved in application directory.

### Search Result Pages
Due to the different in returned variables for both Search by ingredients and Search by Recipe I had to create two similar list view pages. They are both binded to the Recipe View Model where the listview and results are populated from.  SBI page includes the Used ingredients or missing ingredients and SBR includes the cooking time and No of servings.

### Recipe Information Page 
Displays all the information about the selected recipe. It is binded to the Recipe Information View Model where the ListView and results are populated from. There is some white space after each list view however. From research online I found that it's not the best idea to place a listview inside a scrollview, however as there's other information and another list view it's the only solution to the problem which still allows the user to see all the information. I did try to separate all elements onto different rows but it would squash all elements onto one page and remove the scrolling ability.

### Favourites Page
If user has saved recipes from a search results page, then they will be displayed here. The results are loaded through the Favourites View Model (Described below) and databinded to a ListView in the view which can be selected to view more information about the recipe or deleted from the list which removed it from file and the list dynamically as it’s an ObservableCollection.

### Settings Page
If the user selects the sound toggle the Application.Current.Properties to either true or false as a key value pair (“sound”). This is then checked in the favourites page when deleting whether it’s set to true or false.
### Recipe View Model
I wanted to extract as much as possible to View Models to adhere to the MVVC architecture. Also, as all three recipe search pages have similar functionality and return similar data, I have implemented it using one View Model to handle all pages for reusability. Both Search by Ingredient and Search By image just return a list of recipes so they use the same Utils method GetApiData. However, as Search by Recipes returns an object with a nested List of recipes, I had to implement a selection option which handles each type of object along with code to add the base URL to the recipe images. All list objects are ObservableCollection so they can be updated in the view. 

I have also incorporated background task loading which loads the results using INotifyProperty from the BaseViewModel to update the view. This improved the user experience rather then having the app hang while it loads the page with data.

I wanted to have a feature where could swipe to remove a recipe item but it didn’t work too well in testing and was clunky so I have commented it out. Having them all ObservableCollection’s also made it easier when using the same Utils classes across the application. Also, one AddToFavourites method is used which takes the selected recipe from any pages and passes it to the Utils class to be added to the file. I also implemented a PageService class here for alert display and page navigation.

### Image View Model
Again, to extract as much as possible to View Models to adhere to the MVVC architecture, I removed the Google Vision implementation to the View Model. To achieve this when search is selected the file path of the taken picture is converted to binary, a json object is created which is to the API’s requirements and the binary is placed into this with the number of ingredients from the picker. This json object is sent as the body in a http request to the API with the API key. Returned is a list of results which is doubly nested, so I extracted it to a single list to get the information easily. The URL is then created and passed to the SearchByIngredientsListView and then to the RecipesViewModel where the results are instantiated (Described above).

### Recipe information View Model
Using the passed in Id from any of the pages, an API call is made through the Utils class which returns the recipe information object for displaying. As the first call only includes a wall of instructions text, so I found another call that can return details steps which I implemented to improve readability. 

### Favourites View Model 
This View Model gets the favourites from the file and populates the databinded lists which are displayed on the Favourites page. It also handles deleting a recipe from favourites which is described in the Utils class section. I also implemented a PageService class here for alert display and page navigation.

### Utils Class 
Overall, I wanted the Utils class to contain methods that could be resusable throughout the application. To achieve this where I possibly could I implemented generic types which would allow more features to be added easily without change. 
I implemented two method to get API data, one that handles a generic list and other a generic object as a return type, this allowed me to access all the API returns I needed. To access the API I had to use the UniRest nuget package recommended by the API as using the general HTTP method just wouldn’t validate with the API key.

The AddToFavourites method works by first reading from the json file if it exists, if not create it and add the new recipe to the list. Then parses this list back to JSON using NewtonSoft.json and writes it back out to the file.

The RemoveFavouriteFromFile method works similar by first reading from the json file, parse it to a list, remove recipe from that list and then write the JSON back out to the file.

All the above methods use the same method for reading and writing to the file to cut down code.

### Page Service Class and Interface
I also implemented a PageService Interface and class which allowed me to access page specific functionality like navigation and alert display for error handling in all of the View Models. This also extracted more functionality form the .xaml.cs files.
