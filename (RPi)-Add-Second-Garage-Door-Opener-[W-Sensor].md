## Hey, welcome to the second Garage Door Accessory tutorial! ##
*This page has instructions on how to add a second Garage Door file. The second garage file is **sensor integrated**.*

***This only works if you have followed my [existing tutorial](https://youtu.be/03J497Pmve4) after 06/26/2016.***
***
The first command you want to run is: `cd /home/pi/HAP-NodeJS/accessories` 

*This command returns you to HAP-NodeJS accessories folder.* 
***
The second command you want to run is: `sudo wget https://goo.gl/4gSFEF -O GarageDoorOpener2_accessory.js`

*This command downloads a second Garage Door Accessory file so that you can have a second garage*
***
Next you want to run this command: `sudo nano /home/pi/HAP-NodeJS/accessories/GarageDoorOpener2_accessory.js`


*This will open the accessory file for the second garage. Change the sensorPin variable to the pin number of the second garage door sensor.*
***
Next you want to run this command: `sudo cp /home/pi/HAP-NodeJS/python/garage.py /home/pi/HAP-NodeJS/python/garage2.py`

*This will duplicate your existing garage.py file in the python folder.*
***
Next you want to run this command: `sudo nano /home/pi/HAP-NodeJS/python/garage2.py`


*This will open the python file for the second garage. Change the relay variable to the pin number of the second relay.*
***


Completing these steps finishes the process of adding a second garageDoorOpener. Restart your Pi for the new accessory to show up in your new device. Hope that helps!