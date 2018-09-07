Name : Anusha Jasti

Class ID : 18

UMKC Email-ID : ajfmc@mail.umkc.edu

Batch Number : 13

***

# Objective : 
To create webpage for calculating the Calories and the Total Weight of an Item which is being inputed by the user using the Nutritionix API and should use Watson API to get the input whichh the user typed as an audio with the search term as "Whole Chicken".

***
# Approach : 
1. Have to create a project in the webstorm and name the file.
2. Should create a html file and write the respective code in it.
3. We should include 2 API's in our <script> tag in order to retreive the data we requested.
4. The API's which we need to inlude are : 

Nutritionix API : https://api.nutritionix.com/v1_1/search/“Your search term”?results=0:1&fields=*&appId=”Your app ID”&appKey=”Your API key”.

Watson API : https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=f61d1286-72ec-4d67-a0a2-16969a62acac&password=4AmGC8jSSy5G&text=”Your search term”.

5. Firstly we need to have to create our unique app id and app key and replace them in our API in order to access it.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/Screenshot%20(87).png?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/Screenshot%20(80).png?raw=true)

6. The page includes one text box for entering the item we want get the details of.
The page should also have a button representation which upon clicking should display our results.
Our results include the calorie count in grams and the total weight of the item in grams along with the text to speech of the item we entered in the text box.
7. We need to use bootstrap forms in order to provide styling to our page.
8. The page created works on a local host itself and displays the output.

***
# Input : 
* Our Input should have only one text field where we have to enter the name of the item we want to retreive the details of.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/2.PNG?raw=true)

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/Screenshot%20(83).png?raw=true)

***
# Output : 
* In order to get the output we should first enter the item name in the text field.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/Screenshot%20(84).png?raw=true)

* Then upon clicking the Get Details button we will the desired output.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/Screenshot%20(86).png?raw=true)

* One is the calorie count and the total weight of the item using the Nutririonix API.

* The other output is the text to speech output of the item name we entered as input using Watson API which you can find in the YouTube Link.



***
# Code Explanation : 
* Should include appropriate bootstrap forms, angular js tag, and the jquery tag in the starting of the html page to get the desired output.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/1.PNG?raw=true)

* I used the background-image tag in order to get the perfect image for the webpage.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/4.PNG?raw=true)

* Create tags for the respective text fields and the text boxes to display the output which is mentioned in the Input above.
* The main is the <script> tag where we include both the API's there and retreive data from them and display the desired attributes as the output.
![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%203/Documentation/3.PNG?raw=true)


***
# Conclusion : 
On creating this webpage this helps us to learn more about using API and how actually Bootstrap and AngularJS can be used. This helps us to learn more about the AngularJS which is used in this page for retreiving the desired data from the API. This helps us to know more about how to create a Mash-Up Application which is about using two different API's in a single webpage.