## Mobile-Applications-Development-2 Wiki Guide 

Name: Matthew Sloyan

Student ID: G00348036

## Software Used
* Microsoft Visual Studio Community 2017 
  * Version: 15.9.5
## API's Used
* Spoonacular Nutrition, Recipe, and Food API
  * https://rapidapi.com/spoonacular/api/recipe-food-nutrition
* Google Cloud Vision API
  * https://cloud.google.com/vision/
## Nuget Packages used
* Newtonsoft.json - For serializing/deserializing json into objects
* Unirest - Accesing Spoonacular API using HTTP request
* Media - To access camera functionality 
* SimpleAudioPlayer - To play sound on delete
* FormsImageCircle - To improve styling by allowing circular images

## Project Description 
I have designed and developed a “Find My Recipe” Application. Its main feature allows the user to enter a list of ingredients. Then the application returns the most suitable recipes that includes all or some of the ingredients entered, which the user can click/tap for more details to make the recipe. Other features include the ability for the user to search a specific recipe if known, search by image using Google Cloud Vision API, and access their favourite recipes saved in the application. More details for each feature can be found on the user guide or how it works pages wiki pages.

## Project Requirements
1.  **Well-designed UI that is fit for purpose and provides a good user experience.**
    - Overall I wanted the design and UI to be simple, intuitive and easy to use throughout. To achieve this I spent a lot of time laying out elements so that they would be easy to access from a mobile device. Below you'll find some of the decisions made to improve user functionality and design.
    - I placed buttons where they would easily be accessible such as the navigation buttons on the home page. Also the user can easily scroll through pages here as I incorporated tabbed pages. On the Recipe information page, the search button was being covered by the keyboard so to fix this I moved the search button to the top which doesn't look as nice but UI design is more important.
    - I have only included the required information that the user would want such as the recipe title, image and missing ingredients etc for the search results page, so that the user could find out more if they were interested. This is continued on the recipe information page where all the information is laid out how the user would want it E.g image title and recipe information first, then if they were happy they could look at the steps and ingredients below.
    - I also spent time styling the application for example including circular image, graphical image buttons and global styling in the App.xaml file for all elements to give the app a consistent and professional look and feel.
    - I have also incorporated background task loading which loads the recipe search results and recipe information using INotifyProperty from the BaseViewModel to update the view. This improved the user experience rather then having the app hang while it loads the page with data.

2. **Uses some form of data storage. Using settings is not enough, this must be either file storage using a JSON format or a database system (local) to manage the data for the application. The data that is managed can include settings that you read at start up and maintain based on the user preferences.**

    - To incorporated this with the favourites functionality, when a user adds a favourite recipe a json file in storage is read (if exists), it is then parsed into a list, the new recipe is added to the list, the list is parsed to json again using Newtonsoft.json and it written back out to file. This allows users to keep their favourites when they close the app and stops the need for a database implementation as favourites should be just device specific. I have also incorporated storage with the sound option for deleting favourite recipes. Whether it is turned on or not is saved in Application.Current.Properties.
  
3. **Demonstrates appropriate use of the sensors/hardware available on UWP capable devices. These include accelerometer, gyroscope, location services, sound, network service,(connect to server for data), camera, multi touch gestures, pictures, documents. It is not necessary to use multiple sensors, but those used should be documented and justified.**
   - I have incorporated the use of camera functionality using the Media Nuget Plugin. The image taken is then sent as a HTTP request to Google Vision to be scanned. More details and documentation can be found in the "How it works, Research or User Guide" wiki pages. I also incorporated sound functionality on delete of a favourite recipe using the SimpleAudioPlayer nuget package.
   - **Please note:** As the Search by image section relies fully on Google Visions ability to detect objects in images results may vary and was out of my control. In a real world situation the API can be trained with machine learning to detect specific items, but for this project this was not feasible.

4. **The app must be more than a simple information app.**
   - I have created a dynamic recipe application that allows the user access to 365000 recipes using the ingredients they have, the recipe name or by taking a picture of the ingredients on their kitchen counter. Also the user can save the recipes they like to their favourites along with much more.

5. **You need to create a test plan as part of the submission to show how you have tested the application and tracked any issues that have arisen from this testing process.**
     - I have created both a business requirements document and test plan for all the features in the application. I have also conducted my own user testing via UWP and on an Android device where I found various bugs and fixed them. I also documented the bugs and enhancements on the Issues page on GitHub.

## Wiki Pages
* [User Guide](https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/wiki/User-Guide)
* [How it works](https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/wiki/How-it-works)
* [Research](https://github.com/MatthewSloyan/Mobile-Applications-Development-2-Project/wiki/Research)
