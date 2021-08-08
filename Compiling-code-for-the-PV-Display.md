**This Wiki page shows how to modify the config files, compile and flash the code to you ESP. If you want to add custom features to your PV-Display, you've also found the right place!**

Because the project requires some dependencies and using some other tools is more comfortable, building with the Arduino IDE is not recommended.
Instead, installing Visual Studio Code and its PlatformIO (PIO) extension is easier, as it will install the ESP Arduino core, all the required libraries and the correct compilation settings for you automatically.

***

### Installation guide (PlatformIO)
1. Downlaod this repository. Go to the [main page](https://github.com/MoritzLerch/pv_display) of the repository. Click on the green "Download Code" button in the main section where all the files are listed. Then go to "Download ZIP" and download the repo. Make sure to unzip it. (Alternatively you can use git, if you are familiar with it: `git clone https://github.com/MoritzLerch/pv_display.git`)
2. Download and install [Visual Studio Code](https://code.visualstudio.com/) by Microsoft.
3. Open VS Code and go to the Extensions manager (the icon with the stacked blocks in the left bar).
4. Search for `platformio ide` and install the PlatformIO extension.
5. Go to `File -> Open Folder` and open the root pv_display folder (the one that contains `platformio.ini`, _NOT_ the `src` folder).


### Modifying the config files
1. In VS Code, fold out the folder `include`.
2. Rename the two files `example-config.h` to `config.h` _AND_ `example-secrets.h` to `secrets.h`.
3. Open `config.h`. In between the two quotation marks behind `POWERWALL_IP_CONFIG` add the IP-Address of your Powerwall. (Look for it in your router or use some more advanced tool). The line should now look something like this: `#define POWERWALL_IP_CONFIG "192.168.1.9"`
4. Save the file.
5. Open `secrets.h`. Go to step 6 ;-)
6. Behind `WIFI_SSID_SECRETS` add your WiFi SSID (network name) between the two quotation marks. Then add your wifi password in the quotation marks behind `WIFI_PASSWORD_SECRETS`. (Note: The clients in the wireless network have to be able to communicate to the Powerwall to make the display work.)
7. Between the following quotation marks add your Tesla credentials as usual (`TESLA_EMAIL` --> email; `TESLA_PASSWORD` --> password). These are the same credentials you log in with on the Powerwalls WebUI (`http://IP-POWERWALL`).
8. Save the file.
9. You're done configuring the config files. Get yourself a drink, it's getting a little bit more nerve-wracking now.


### Compilation guide (PlatformIO)
1. In the blue bottom bar, hit the checkmark to compile the project or the arrow pointing right to compile and upload (make sure to connect the ESP8266 to USB first)! Good Luck!
2. Watch PlatformIO do it's thing.
3. After the compilation your screen should light up and display something. (If it does not, try turning the little potentiometer on the back of the I²C board.)

Success! You can now return to the [quick-start guide](https://github.com/MoritzLerch/pv_display/wiki#quick-start-guide).