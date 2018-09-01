# Objective : Have to create a weather page in order to get the weather and climate conditions of a particular place for the next 5 hours.
***

# Approach : 
1. Have to create a project in the webstorm and name the file.
2. Should create a html file and write the respective code in it.
3. We should include the weather API http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/state code/cityname.json in order to retreive the data we requested.
4. The page includes two text boxes.
   One for the State Code and the other for the City Name.
5. The page should also have a button representation which upon clicking should display our results.
   Our results include the 5 hour temperatures and the condition of the place requested.
6. We need to use bootstrap forms in order to provide styling to our page.
7. The page created works on a local host itself.

***
# Input : 
* Input should consist of two text fields
* One is the City name and the other is the state code of it.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/Capture2.PNG?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/Screenshot%20(69).png?raw=true)

***
# Output : 
* For the output first we have to enter the city name and state code.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/Screenshot%20(70).png?raw=true)

* Then upon clicking the Show Weather option our output is being displayed.
* The output consists of the weather conditions and temperature of the city at 5 consecutive hours.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/Screenshot%20(68).png?raw=true)
***
# Code Explanation : 
* Should include appropriate bootstrap forms in the starting of the html page to get the desired layout.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/23.PNG?raw=true)

* Inclusion of Jumbotron in the html code gives us a nicer look of the output in a much better way.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/24.PNG?raw=true)

* Should use the ng-repeat to iterate the weather api for 5 consecutive hours.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/Capture%203.PNG?raw=true)

* Angular Js Script consists of the API through which the data is being retreived as our output.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%202/Documentation/25.PNG?raw=true)


***
# Conclusion:
On creating this webpage this hepls us to learn more about using API and how actually Bootstrap and AngularJS can be used.
This helps us to learn more about the AngularJS and the ng-repeat function which is used in this page for finding the temperature and the conditions at different hours.



