## Initial research
Throughout this project I conducted a lot of research especially before I began to ensure I could achieve my goals. I began by looking up the Xamarin Docs to see what was achievable with the framework and where to go with it. I also researched various ideas and thoughts I had using the internet and the Google Play Store to see what was out there. I went through many ideas such as a fitness tracker, college planner and medication reminder but they were not resonating with me, so I thought of the things I enjoy doing which included cooking and eating healthy, so I decided to explore that a little more.

With that in mind I researched other apps and found loads of recipe related apps, but they could only search for recipes by name which is great, but what if you don’t know what you wanted to make, and only knew what ingredients you had. I wanted to solve this problem as it would be handy for my own life and useful as a business proposal. Based on this, I thought an API would be best suited as it would allow the user to access thousands of recipes easily at their fingertips. I also decided to use API’s as I’ve worked with them before and I wanted to learn more. I began to research various API’s and found a suitable one called “Recipe - Food – Nutrition” by spoonacular (linked in references), which allows access to 365,000 recipes and 86,000 food products. It also allows for natural language queries for all kinds of inputs. With this knowledge I decided to go ahead with developing my ideas for a Find by Ingredients Application.

## Development & Technology Research
### Spoonacular API
As the API was the main driving force of my application, I began to research the recipe API first in-depth. I found out it is a freemium API which allows for 50 free API calls a day. I also noted the possible API calls that would be useful to me like "Search Recipes by Ingredients", "Search Recipes", "Get Recipe Information", "Get Random Recipes". Each of these calls used a specific URL that parameters could be passed to get results. Below is an example of a search by ingredients call. In my application I will pass in the input ingredients into the ingredient's sections with the and (%2C) operator if needed.

> "https://spoonacular-recipe-food-nutrition-v1.p.rapidapi.com/recipes/findByIngredients?number=5&ranking=1&ignorePantry=false&ingredients=apples%2Cflour%2Csugar"

### Google Cloud Vision
From there I began to research Google's Cloud Vision API which I was very interested in using as I wanted to learn more about the technology. I found out there is two ways of achieving it. The first through the code itself implementing their libraries but from research it seems that it is now available to Xamarin forms. The second way was to pass the image as binary data in a HTTP request to the cloud and get the results back. This is the way I decided to go as it was achievable. 

I also wanted to be able to detect multiple objects in an image so from the documentation the type would have to be set to "Object Localization". I found that the API is extremely good at detecting very specific things like faces, trees, etc but it may have problems with ingredients that aren't very unique which would be a technical limitation. Further tests would be required to see results. Lastly, Google Vision can be trained using machine learning to detect specific items but for this project that kind of work wouldn't be feasible, however it could produce better results.

#### Google Vision Initial Tests
The API can be tested on the website itself (Linked below), which I conducted my initial with. I tested it by first taking a picture of a fridge of ingredients but as the image was too complicated it didn't work too well. I then started to try it with just singular ingredients on a clear background which worked perfectly. I also tried a few ingredients together which worked but to work best they needed to be spaced out and on a clear background like a kitchen counter. From this research I was satisfied that it would produce acceptable results under certain circumstances.

### Other Research through development
* MVVM & how it works
* Generic types and Generic methods

### References
* https://rapidapi.com/spoonacular/api/recipe-food-nutrition
* https://cloud.google.com/vision/