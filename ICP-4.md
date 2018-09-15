Name : Anusha Jasti

Class ID : 18

UMKC Email-ID : ajfmc@mail.umkc.edu

Batch Number : 13

***

# Objective : 
Create an Android Application where we can translate th text input from English Language to any other Language.


# Approach : 
1. First we need to create an android application.
2. Assign and Configure an activity to the project.
3. Create a Virtual device by selecting the required  form factors and our device is created.
4. Create a Login Page where the user is required to enter the credentials to use the application.
5. Validations are added in Java to throw error if username or password is wrong.
6. Once the credentials entered are verified, then user can now translate text from english to any other language form the dropdown menu.
7. We create a button here which upon click translates the text to our desired language.
8. We use the translate API which is called upon clicking the "Translate" button.
  API : 


# Input : 
* Upon running the application we get the Login Page displayed where the user needs to enter the correct credentials in order to proceed using the app.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Login%20Page.png?raw=true)

* Upon successful verification of the user credentials we get to our next page where the translation of text takes place.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/TranslateMain.png?raw=true)

* We have to choose the language to which our text should be converted from the drop down menu.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Dropdown1.png?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Dropdown.png?raw=true)

* Then enter the desired text which is to be translated.
* Click on the "Translate" button to get our output. 


# Output : 
* Validating the user

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Credentials.png?raw=true)

* The text entered in english is converted to our desired language upon clicking the "Translate" button.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Output%201.png?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Output1.png?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Output2.png?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Output3.png?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Output4.png?raw=true)


# Code Explanation : 
* The first page of our application is our login page where we need to check the credentials of a user.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/CredentialCheck.PNG?raw=true)

* We include the getURl function in order to retrieve data from the yandex API.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/API.PNG?raw=true)

* for the languages to be displayed as the dropdown menu we use the Spinner function and the code to include different types of languages is shown below.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Language.PNG?raw=true)

* This allows the application to retrieve the desired data from the API upon clicking the "Translate" button.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Translate.PNG?raw=true)

* This allows the user to logout of the page and return to the Login Page.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%204/Documentation/Logout.PNG?raw=true)


# Conclusion : 
* Creation of an Andriod Application using the Android Studio.
* Checking and validating the user login credentials in order to allow access to the application for the user.
* Using of an API in the Android Application.
