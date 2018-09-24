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
buttons photo
* We use the INTENT function in order to redirect the process to desired java files upon clicking the buttons.
onclick png
* To click a picture using the Camera Option, the Application asks for permissions to take pictures and record video through this application.
camera request png
* In the Similar way, Upon clicking the "Get Current Location" button , the Application asks for permissions to get the location of the device.
LocationRequest png
* We get the user's last location using the getLastKnownLocation function with variable as GPS_PROVIDER.
getlocation png
* We should use a pointer to represent the current location which could be a default marker.
marker png

## Output : 
output 1
* Upon Clicking the "Take Photo" option we can click a photo of our surroundings or ourself using the camera app in the Phone.
Output 2 
* Upon clicking the "Get Current Location" button, it redirects to google maps where the user's current location is being displayed along with the Latitude and Longitude.
output 3

## 

