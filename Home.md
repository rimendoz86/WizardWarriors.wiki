Projects Due
     1 Group - Game
     2 Individual - Survey/Shopping Cart

2 Projects to present Monday June 3, 2019  @ 11am to 1:30pm
     Group and 1 Individual Project of your choice.

App/Project Requirements 
     
  Write-up/Documentation to include the following

     Description/Rules/Diagram-UML/Screen Shots/Code/Github Link

     Folder/Files Layout

     ### Describe Where and How in-code were the follow concepts used,
1. MVC - How you delineated your objects
The Javascript project is Broken into an MVC Pattern Each singleton is it's own file for each the homepage and the game screen, the models are shared in the models.js
PHP is a Object Factory Using Repository Pattern, APIBase and Connection are the factories and the models are based on the controller and a shared models are in a Models.php file.
2.  Objects - Javascript/PHP - Serialization Passing info with Javascript Objects to PHP Objects with Cookies
Serialization is used when passing the request body and request from and to the AJAX request in Models.js and the API Endpoint in APIBase.php and files in the repository;
3.  Reading/Writing Files/Local Storage JSON - Javascript
This project uses JS Session storage to pass the Credentials and GameStats from the login page to the game screen.
The user credentials are stored in the Backend PHP session storage for security reasons. 
4.  Databases SQL - Identify Entities, Xref, and Enum Tables
This database uses xref and entity tables for the management of the survey questions, answers and survey assignments.
Using AJAX calls and the php api users can: 
* login, 
* register, 
* see top 20 games,
* save game every level up,
* close out and save the gamestats when the player dies,
* see unfinished saved games. 
5.  Form Validation - Reqular Expressions 
 This project contains a regex class and a string extension method defined in Models.js
6.  User-Admin-Login
There are no admins for this game, all users are regular users,
7.  Cookies - Sessions - Securing Pages
The only cookie used is for the PHP session
The authentication session is stored in the Backend/PHP for security reasons, once logged in any user based queries made are pulled from the session data instead of the request.

Extra Credit - pthreads Parallel processing
Asynchronous code is used in each AJAX request using JS Promise. This sends the command to the event cycle and continues script execution for the next MicroTask/Callback event. this allows full application usage without page navigation. 