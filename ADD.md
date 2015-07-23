Umbralert
by Yerin Im

<Objective>

Umbralert detects the likely of rain for every day.  If the probability of rain is high on that day, Umbralert will send a push notification to the user’s phone reminding the user to bring an umbrella. 

<Audience>

There are plenty of people who got soaked in rain while walking on a street. In those situations, people mostly felt frustrated, terrible, and unprepared. Umbralert is for every people who wish to be informed of a rainy day ahead of them. Then they can leave home bring an umbrella with them so they don’t have to be attacked by spontaneous rain. This app will makes users feel independent and responsible.

Umbralert is especially good for people who don’t check the weather daily. This app doesn’t require or make one feel responsibility to form a new habit of checking the weather every day.  People can get the necessary information they need to avoid getting wet in the rain, without having to put effort towards checking the weather every day. This app will run on a daily basis and check the weather for the user. The apps simplifies people's lives then will no longer need to invest their time every day to check the weather.  


<Technical>
 
External Services: Open Weather Map API, GPS API

View/View Controllers/Classes: 

* foldedUmbViewController
* openUmbViewController
* Tutorial/Introduction Page View Controller
* PushNotification.swf
* CurrentLocation.swf
* weatherAPI.swf
* weatherDisplay view controller
*appDelegate.swf

1.A view controller with a folded umbrella and an exclamation mark shape button
->Class: TBD (either need a class for creating a transition between a first screen to a second screen. Or just only use main storyboard)

2.A view controller with an opened umbrella with an exclamation mark
->Don't need a class
->Pure graphics

3.Tutorial/Introduction: Two screens of view controllers that use page view controller as a navigation. These screens will introduce and tell the users how the app works. - Page view controller
->Needs two classes: Main View Controller that has a pageViewControllerDataSource delegate and a supporting view controller

4.User's name (UI): A view controller that allows users to type in their name
->Needs one class


3.Location View Controller : A view controller for searching a user's current location
->It has a CLLocationManagerDelegate
->Don't need a view controller

4.A Class for push notifications 
->Don't need a view controller

5.A final view controller
->Display Hello message with a user's name
->Display a user's current location & current possibility of rain


Data Models: 





<Experience> 

Umbralert is super easy, simple and quick to use! Unlike traditional apps that require a user to access the app itself every time they wish to use it, this app will quietly operate in the background. The app will spot a rainy day for users and send them a push notification that tell them to bring an umbrella on a daily basis. The users only need to spend five minutes of their time to set a current location at the beginning of use and then never have to touch it. 

e.g. 
Umbrella
Reminder
Weather
Alarm


<MVP Milestones>

Week 5 July 16 ~ July 23

[]Install "Current Location" function 
[]Display on the screen to see if it works
[]Implement Weather API
[]Create a page: When a user opens the app, grab the user's location and display a location.
[]Implement push notification function
[]Add "Done" button at the end of the tutorial screen. 

Week 6 July 24 ~ July 31
[]Create the animation logo - use sketch
[]Create introduction and tutorial page 
[]Add "Done" button at the end of the tutorial screen. 
[]Create user input page


Week 7 Aug 2 ~ Aug 9

Week 8 Aug 10 ~ Aug 16




