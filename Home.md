![](https://2hbc6o2wz3pg6vt5d48le2j1-wpengine.netdna-ssl.com/wp-content/uploads/2017/04/phunware.png)


**Welcome to the PhunWeather wiki!**


# **Interview Project Assignment (Android)**

**Overview**

Create a list-based application that allows the user to fetch weather information from a weather services API of your choice. The user should be able to add/remove zip codes from the list. Please focus effort on the weather services API interface. The application UI should be functional – it doesn't have to be pretty.

Once you have completed the assignment to the best of your ability please send Paul Clark a link to a GitHub or BitBucket repository containing the project. You will be required to present your project assignment. The presentation and questions shouldn't last longer than 30 minutes. 

Your presentation should encompass the following:
Summary detailing project requirements
Detail challenges experienced
Walk through code implementation
Detail improvements you would make if you had additional time.

NOTE: There is no deadline for this assignment. Proceed at your own pace.
Third-Party Libraries
You can use whatever code or 3rd party libraries you desire.  Here are some possible libraries you may want to use:

* Retrofit, OkHTTP
* GSON, Moshi
* Picasso, Glide

**Suggested Weather Services APIs**
You can use any weather services API you like. Here are some possible weather services API you may want to use:

* [Weather Underground](http://www.wunderground.com/weather/api/)
* [Dark Sky](https://developer.forecast.io/docs)
* [Open Weather Map](http://openweathermap.org/api)

**Evaluation**
We will be evaluating your app against a few criteria:

Code/project organization
Android fundamentals
Android API design/best practices
Error handling/validation
Presentation

We suggest that you start a new project in Android Studio for this exercise.

Don’t be afraid if you get stuck on a particular area, or think that it will take you too long to complete.  When you have something you are comfortable with send it along!  Just let us know which parts of the assignment have been omitted - you will not be evaluated on features that are left out in this manner.

Helpful Reading
Android Training
Communicating with Other Fragments
Building a Flexible UI
Adding an Easy Share Action
API Guides: Action Bar
Android Design Guidelines
Android Architecture Components


**Requirements**

Create a list-based application where the list should be pre-populated with at least 3 entries, where each entry represents a different US zip code.  
There should be an 'Add' button that allows the user to add additional zip codes into the list which fetches weather information from a weather service API.
When adding a zip code, the user should be presented with a 'Details’ page containing weather information for the zip code.
Tapping on a zip code list item will make an API call to a weather service of your choice and display the weather data in a detail activity. Ideally, the weather results are cached.
The user should be able to navigate back to the zip code list and select another zip and display the 'Details' page for it. 

**Special Considerations**
The code interacting with the weather API should be properly encapsulated using best practices when designing Android. Treat the code interacting with the weather service API as you would a production SDK/library.
Time allowing, please use as many of the appropriate Google Architecture Components as possible.  Things like LiveData, Room and Navigation might be particularly useful in this homework assignment.
Java vs Kotlin: Entirely up to you!  Homework assignments created in Kotlin are definitely encouraged though.



