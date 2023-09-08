<!-- this is a comment: anything between a "not arrow" and "end arrow" don't show up but exist" -->
<!-- Show how to build a heading and add the headers for the design -->
<!-- the *** = add a horizontal line to split these up -->
# This is an example of a design artifact for wireframes, class diagrams, and to be used for other artifacts.

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch
Below is a draft sketch of the UI (wireframe mockup):
<!-- We'll link to our diagram in the diagrams folder within our repository -->
![Wireframe for mobile app conversion](https://github.com/RequirementsEngineeringTemplate/System-Analysis-[Project/blob/main/diagrams/wireframe_example.jpg)]
[Picture of Mid-Fidelity Wireframe] (https://github.com/chloeb2123/SystemAnalysisProject/blob/main/images/Mid%20App%20Wireframe.jpeg)

<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
The major functions we chose to do were the Millikin University Home page, the Millikin University Athletics page, the Millikin University Football page, and the Millikin University Football Schedule page. 

1. On the Millikin University Home page we made sure we included the side bar that stores the main links that students, potential students, and others would use. We also added several images that are important to Millikin University. We also included the search bar for users to search and find anything they need. At the footer of the page, we made sure the contact information and address was listed. There is also a link "Millikin University" that will take the user back to the main homepage. 

2. On the Millikin University Athletics page, we made sure to include the important links that users would use (the sports, the athletic department, and facilities). We also included the search bar, images, and the contact information/location for the same reason. We also added a list of the upcoming events for all Millikin Athletics. We did this so users can view the upcoming events for all sports on one page. There is also a link "Millikin University" that will take the user back to the main homepage. 

3. On the Millikin University Football page, we made sure to include the important links that users would use (the sports, the athletic department, facilities, and others). Also, there are links that are only used for the football team, for example the roster for any year. There is also a search bar and images of the team that users can use and view. There is also a list of events that display the upcoming games. There is also a calendar that shows the same events. There are also links to the social media pages and some videos of the football team. Towards the bottom of the page, it displays the "Athletes of the Week." There is also a link "Millikin University" that will take the user back to the main homepage. 

4. On the Millikin University Football Schedule page, we made sure to include the important links that users would use (the sports, the athletic department, facilities, and others). Also, there are links that are only used for the football team, for example the roster for any year. But this page is specifically for the schedule of all games. There are also two filters on this page: game location and year. The options for the game locations are whether the events are at home, away, or neutral. For the year filter, users can view this season or past seasons. The main part of the screen will be a large text box that displays the schedule (date, opponent, time, location, etc.). There is also a search bar. The footer of the page displays the sponsors of Millikin University Athletics, the social media accounts, and other general information that is needed. There is also a link "Millikin University" that will take the user back to the main homepage. 

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Changes made to convert functions
Some changes we made to convert the functions to a mobile app was condensing several links on each page. We created a sidebar that would hold those links and when the user click on the arrow, it will display the additional links. 

If the conversion is shown in the wireframe, make sure to reference it (_in the wireframe you can see that we converted the hamburger menu to a hotdog_).

<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Pages with Items added or removed
1. On the Homepage, we took out large informational sections that would take up too much room on the app. Those links would be found elsewhere. We wanted to keep the page simple and easy to read, having several pictures and quick links that almost all users would use. We thought that almost all app users would already applied or know that they want to attend Millikin University.

2. On the Athletics page, we removed the "Athlete of the Week" section, and the video section. We wanted to display important information about Millikin Athletics. 

3. On the football page, we kept everything and removed nothing. 

4. On the football schedule page, we kept everything and condensed some parts into other sections.  

<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. 3 of the 5 "apply now" buttons
    * Due to the small screen size we only kept the essential so it doesn't seem like we're just shouting at people
2. the other thing
    * a reason here

No other items were removed from the initial mockup.

***
# Initial Class Diagram sketch
![picture of Class UML diagram](https://github.com/chloeb2123/SystemAnalysisProject/blob/main/images/Class%20UML.jpg)

1.	The classes I chose were student, person, courses, and faculty. All four of these classes relate to each other, university. The first class, person, I found all the functions that have a large array of meanings. Those functions can branch off to other classes.  When finding functions for the other three classes, student, courses, and faculty, I had to think more specifically. I had to think what information others would need to know about each class.
2.	Breaking down a project into needed objects and functions helps with planning by covering all the essential components of the business, or project. You will find everything that you need to make the project successful and make the client happy. You may not use this method when you are updating the project. If all the classes and functions are created, then there is no need to update or fix them. 


