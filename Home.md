## Project: Game

### App/Project Requirements 
See Business Requirement Wiki page

### Description/Rules/Diagram-UML/Screen Shots/Code/Github Link
https://github.com/rimendoz86/WizardWarriors

### Folder/Files Layout
```
|   filetree.txt
|   index.html
|   ProjectReportOuts.txt
|   styles.css
|   
+---.gitignore
|       .gitignore
|       
+---assets
|       wizard.jpg
|       
+---Database
|   +---00-Database
|   |       Database.sql
|   |       Security.sql
|   |       
|   +---01-Tables
|   |       entity_gamestats.sql
|   |       Entity_Saves.sql
|   |       Entity_User.sql
|   |       
|   \---02-SavedQueries
|           Entity_Users_Insert.sql
|           
+---Game
|   |   index.html
|   |   jsconfig.json
|   |   
|   +---assets
|   |       background.jpg
|   |       gameBackground.jpg
|   |       
|   +---scripts
|   |       Binding.js
|   |       Controller.js
|   |       Game.js
|   |       Model.js
|   |       View.js
|   |       
|   \---styles
|           style.css
|           
+---Research
|   +---Classes
|   |       Ally.cpp
|   |       Mob.cpp
|   |       Npc.cpp
|   |       Player.cpp
|   |       StoryCharacter.cpp
|   |       Vitals.cpp
|   |       
|   +---KeyBinding
|   |   |   index.html
|   |   |   
|   |   +---scripts
|   |   |   |   Bindings.js
|   |   |   |   Controller.js
|   |   |   |   Init.js
|   |   |   |   Model.js
|   |   |   |   View.js
|   |   |   |   
|   |   |   \---Models
|   |   |           DomInfo.Model.js
|   |   |           KeyBind.Model.js
|   |   |           Player.Model.js
|   |   |           
|   |   \---style
|   |           style.css
|   |           
|   +---MouseTracking
|   |       index.htm
|   |       
|   +---SampleCPPProject
|   |   |   .dep.inc
|   |   |   .gitignore
|   |   |   main.cpp
|   |   |   Makefile
|   |   |   
|   |   \---nbproject
|   |       |   configurations.xml
|   |       |   Makefile-Debug.mk
|   |       |   Makefile-impl.mk
|   |       |   Makefile-Release.mk
|   |       |   Makefile-variables.mk
|   |       |   Package-Debug.bash
|   |       |   Package-Release.bash
|   |       |   project.xml
|   |       |   
|   |       \---private
|   |               configurations.xml
|   |               cpp_standard_headers_indexer.cpp
|   |               c_standard_headers_indexer.c
|   |               launcher.properties
|   |               Makefile-variables.mk
|   |               private.xml
|   |               
|   \---TicTacToe
|       |   index.html
|       |   
|       +---assets
|       |       010_x-512.png
|       |       circle-512.png
|       |       
|       +---scripts
|       |   |   Bindings.js
|       |   |   Controller.js
|       |   |   Game.js
|       |   |   Model.js
|       |   |   View.js
|       |   |   
|       |   \---Models
|       |           DomInfo.Model.js
|       |           KeyBind.Model.js
|       |           Tic.Model.js
|       |           
|       \---style
|               style.css
|               
+---scripts
|       Binding.js
|       Controller.js
|       Model.js
|       Models.js
|       View.js
|       
+---WizardWarriorsC++
|   |   .dep.inc
|   |   Character.cpp
|   |   Character.h
|   |   Enemy.cpp
|   |   Enemy.h
|   |   main.cpp
|   |   Makefile
|   |   Player.cpp
|   |   Player.h
|   |   Weapon.cpp
|   |   Weapon.h
|   |   
|   +---build
|   |   \---Debug
|   |       \---GNU-MacOSX
|   |               Character.o
|   |               Character.o.d
|   |               Enemy.o
|   |               Enemy.o.d
|   |               main.o
|   |               main.o.d
|   |               Player.o
|   |               Player.o.d
|   |               Weapon.o
|   |               Weapon.o.d
|   |               
|   +---dist
|   |   \---Debug
|   |       \---GNU-MacOSX
|   |               wizardwarriorsc__
|   |               
|   \---nbproject
|       |   configurations.xml
|       |   Makefile-Debug.mk
|       |   Makefile-impl.mk
|       |   Makefile-Release.mk
|       |   Makefile-variables.mk
|       |   Package-Debug.bash
|       |   Package-Release.bash
|       |   project.xml
|       |   
|       \---private
|               configurations.xml
|               cpp_standard_headers_indexer.cpp
|               c_standard_headers_indexer.c
|               launcher.properties
|               Makefile-variables.mk
|               private.xml
|               
\---_API
    |   APIBase.php
    |   Model.php
    |   Models.php
    |   
    +---Controllers
    |       GameStats.php
    |       Login.php
    |       Score.php
    |       User.php
    |       
    \---Data
            Connection.php
            Repository.php
```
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