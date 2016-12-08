<h1>NeedARide App</h1>
Welcome to the NeedARide wiki!




<h2>Technical Details</h2>
NeedARide uses Spring MVC Framework. The application logic is exposed as a RESTful API, and has angularjs web client and an android client. The users can access the application two ways
 Through a native android application client, which enables the users to     
   access the portal on the go.
 Through a web browser, which talks to an AngularJS web client.
 Application uses MongoDB as database, geospatial indexing in Mongo database makes querying faster , making the application more efficient and  highly scalable. Spring Data with MongoDB repository is used for database access.
The portal may be extended in future with a iPhone application client.

Part 1<br>
UI - AngularJS, Twitter Bootstrap, HTML5<br>
Business - Spring MVC Restful API<br>
Database - MongoDB, Spring Mongo Repository<br>
<br><br>
Part2<br>
Android  with Google Location API.
Rest API Consumed
<br><br>

<h2>Application Features </h2>
 Search and register for available rides to your destination . 
Application has the ability to automatically pickup location of the user, from Google Map in  Android application, if  location services are enabled in web  browser.
 If matching rides are not available, register for a ride, and the rider  will be notified as soon as one becomes available.
 Offer a ride in app, and you will be notified when riders accept your ride.	 
User can go to his profile to get details of his ride offers




