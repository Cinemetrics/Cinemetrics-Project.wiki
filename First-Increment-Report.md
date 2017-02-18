# CINEMETRICS

### FIRST INCREMENT REPORT


All the features we have developed for this increment, describing the design, implementation, testing, and deployment (including the precise descriptions and screenshots).

**1. EXISTING SERVICES / REST API:**

We have used TMDBI API, which is the rest implemented API which gives the results of the movies. Please find the below link for reference.

https://www.themoviedb.org/documentation/api

**2.	Detail Design of Features:**

**i.	ARCHITECTURE DIAGRAM: **

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Gayathri/Architecture.png)

**ii.	CLASS DIAGRAM:**

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Esha/ClassDiagram.jpg)

**iii.	LOGO:**

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/LOGO.jpg)

**iv.	LANDING PAGE:**

On click of logo in android application, landing page will be loaded. UI wireframe is as below

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Lavanya/landing.JPG)

**v.      LOGIN AND REGISTRATION:**

On click of Login in landing page user is redirected to Login screen. Below are the UI wireframe and sequence diagram of login and registration.

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Lavanya/signin.JPG)
![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Lavanya/signup.JPG)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Lavanya/sequence.JPG)


**vi.	 GET STARTED:**

There are two types of users, Normal user and Registered user.
Normal user can click of GET STARTED and view the movie search screen and movie description. 
Registered user has access to check the movie count and have chance to add the movies to favourite list or watched list or to be watched list.


**vii.	 SEARCH SCREEN:**

Search screen contains a search bar with mike option along with best movies in the current year. Voice to Text functionality is available. If the user swipes left or right on the movie list then that movie row will be cleared from the list.

Normal User Search Screen:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/NormalUserSearchScreen.JPG)

Registered User Search Screen:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/RegisteredUserSearchScreen.JPG)

Sequence Diagram:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/SearchSequenceDiagram.JPG)

**viii.	SIDE MENU**

Side menu for normal user and registered user are as below

Normal User:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/menu2.JPG)

Registered User:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/menu3.JPG)

**ix.	 MOVIE DESCRIPTION SCREEN**

Movie description screen contains the movie details like poster, movie title, release date, genre etc. YouTube trailer is available. If VR enabled trailer is available, then user can view in google cardboard. User can also share the movie description to social media with comments. Below are the UI wireframes and sequence diagram:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Esha/Wireframe_MovieDetailsPage%26TrailerPage.jpg)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Esha/SequenceDiagram_MovieDetailsPage%26TrailerPage.jpg)

**x.	STATISTICS PAGE**

On click of Movie Count on the search screen, user is redirected to statistics page. Pie chart based on genre of watched list is displayed by default and the description of the chart. User can filter the chart and alter the pie chart by selecting options like language, year etc. Below are the UI wireframes and sequence diagram.

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Gayathri/Movie%20Count%20(1).png)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Gayathri/sequence_MovieCount.jpg)

**xi.	WATCHED LIST, TO BE WATCHED LIST, FAVORITES LIST**

On selection of Watched List, watched movie details will be shown on the screen.

On selection of To Be Watched List, to be watched movie details will be shown on the screen.

On selection of Favourite List, favourite movie details will be shown on the screen.

When the user toggles the options to add into lists on the search screen or movie description screen, details will be stored into database.

Details will be fetched from database on selection of these pages. User can also toggle these options on these screens. 

Below are the UI wireframes and sequence diagram.

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/RegisteredUserWatchedList.JPG)
![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/RegisteredUserNotWatchedList.JPG)
![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/RegisteredUserFavoriteList.JPG)


![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/ListSequenceDiagram.JPG)

**BURNDOWN CHART: **

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/BurndownIncrement1-1.JPG.png)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/BurndownIncrement1-2.JPG.png)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/BurndownIncrement1-3.JPG.png)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/BurndownIncrement2.JPG.png)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/BurndownIncrement3.JPG.png)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/BurndownIncrement4.JPG.png)


**INCREMENT 1: **

Design plan, Architecture Diagram, Class Diagram, UI wireframes and sequence diagrams for all modules, Revised project proposal, Project Documentation, Tasks creation for all increments. Login and Registration pages implementation, testing and deployment.

Below is the github link for the tasks created and user stories:

https://github.com/Cinemetrics/Cinemetrics-Project/issues?q=is%3Aissue+milestone%3A%22Increment+1%22+is%3Aclosed

**3.	IMPLEMENTATION: **


Partial implementation of Login page and Registration page is completed in this increment.


**4.	TESTING: **

Testing for the login and registration is performed.

**5.	DEPLOYMENT: **

Below are the screenshots of the implemented code

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/LoginPage1.jpeg)
![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/LoginPage2.jpeg)

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/LoginPage3.jpeg)

On click of SIGNIN / REGISTER:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/OnClickofSignin.jpeg)

On Click of REGISTER:

![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/RegistrationPage.jpeg)
![](https://github.com/Cinemetrics/Cinemetrics-Project/blob/master/Documentation/Vinuthna/OnSuccessOfRegistration.jpeg)

**GIT HUB **

Source code: https://github.com/Cinemetrics/Cinemetrics-Project/tree/master/Source/Cinemetrics

WIKI page: https://github.com/Cinemetrics/Cinemetrics-Project/wiki/First-Increment-Report

Project Plan: https://github.com/Cinemetrics/Cinemetrics-Project/wiki/Cinemetrics-Project-Plan

Implementation: https://github.com/Cinemetrics/Cinemetrics-Project/wiki/First-Increment-Implementation


**6.	PROJECT MANAGEMENT**

**Implementation status report:** **COMPLETED**

**Work completed:**  
• Description: 
Revised Project Proposal, Project Plan. First Increment Report. UI wireframes and sequence diagrams for search screen, watched/to be watched/favourite list screen, side menu.  Created tasks assigned for all the increments. Registration Page implementation.
• Responsibility (Task, Person): 
Vinuthna Gummadi

• Description:
Architecture Diagram, UI wireframes and sequence diagrams for statistics page. Created tasks assigned for all increments. Testing of Login Page.
• Responsibility (Task, Person):
Penumetcha,Jnana Gayathri

• Description:
Class Diagram. UI wireframes and sequence diagram for movie description page. Created tasks assigned for all increments. Login code implementation.
• Responsibility (Task, Person):
Mayuri,Esha

• Description:
UI wireframes and sequence diagram for login and registration screens. Created tasks assigned for all increments. Login code testing
• Responsibility (Task, Person):
Cheldhi,Lavanya

 **Work to be completed **
	No work pending.

 **Issues/Concerns**
	No issues

**7.	Bibliography**
https://www.themoviedb.org/documentation/api 








