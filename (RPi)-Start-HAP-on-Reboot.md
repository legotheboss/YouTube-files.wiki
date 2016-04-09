## Hey, welcome to the HAP-NodeJS boot tutorial page! ##
*This page has instructions on how to start HAP-NodeJS during boot, on your Raspberry Pi!*

_Ensure your HAP-NodeJS directory is /home/pi/HAP-NodeJS... If you used my video to install, you should be fine._

***
The first command you want to run is: `cd ~` 

*This command returns you to your home directory.*
***
The second command you want to run is: `sudo npm install forever -g`

*This command starts the installation process. This can take 5-10 minutes. If it takes longer, reboot your Raspberry Pi*
***
The third command you want to run is: `sudo nano /etc/rc.local`

*This command opens nano and allows you to edit the rc.local file*
***
Now, you want to add code before the "exit 0" line. Add this line before "exit 0":

`sudo forever start /home/pi/HAP-NodeJS/BridgedCore.js`

_Be sure to change BridgedCore.js to Core.js if you are using Core.js. If you don't know what Core.js is, you can ignore this step._
*This tells the Raspberry Pi to start HAP-NodeJS at startup*
***
Save and exit the **rc.local** file once you are done. Then, reboot your Pi and HAP-NodeJS should automatically start!

Learn more about *forever* [here](https://www.npmjs.com/package/forever).