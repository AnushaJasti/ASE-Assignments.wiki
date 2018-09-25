Name : Anusha Jasti

Class ID : 18

UMKC Email id : ajfmc@mail.umkc.edu

Batch Number : 13

***
## Objective : 

To display user’s current location using a marker on the map along with the details of Latitude and Longitude of the location.

## Approach : 
Retreiving the user's current location and the longitude and longitude using the Google Maps SDK for Android.

## Input : 
* Create an API for Google Maps SDK for Android 
* In the main page we create two buttons.

One for the Camera Option and other for the Current Location Option.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/Buttons.PNG?raw=true)


* We use the INTENT function in order to redirect the process to desired java files upon clicking the buttons.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/OnClick.PNG?raw=true)


* To click a picture using the Camera Option, the Application asks for permissions to take pictures and record video through this application.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/CameraRequest.PNG?raw=true)


* In the Similar way, Upon clicking the "Get Current Location" button , the Application asks for permissions to get the location of the device.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/LocationRequest.PNG?raw=true)


* We get the user's last location using the getLastKnownLocation function with variable as GPS_PROVIDER.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/GetLocation.PNG?raw=true)


* We should use a pointer to represent the current location which could be a default marker.

![](https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/Marker.PNG?raw=true)


## Output : 

<img src="https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/Output%201.jpg?raw=true"  height="500" width="300">


* Upon Clicking the "Take Photo" option we can click a photo of our surroundings or ourself using the camera app in the Phone.

<img src="https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/Output%202.jpg?raw=true"  height="500" width="300">


* Upon clicking the "Get Current Location" button, it redirects to google maps where the user's current location is being displayed along with the Latitude and Longitude.

<img src="https://github.com/AnushaJasti/ASE-Assignments/blob/master/ICP%205/Documentation/Output3.jpg?raw=true"  height="500" width="300">

