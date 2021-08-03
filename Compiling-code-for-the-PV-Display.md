**This Wiki page shows how to modify the config files, compile and flash the code to you ESP. If you want to add custom features to your PV-Display, you've also found the right place!**

Because the project requires some dependencies and using some other tools is more comfortable, building with the Arduino IDE is not recommended.
Instead, installing Visual Studio Code and its PlatformIO (PIO) extension is easier, as it will install the ESP Arduino core, all the required libraries and the correct compilation settings for you automatically.

***

### Installation guide (PlatformIO)
0. Make sure Git client is installed on your system. If it isn't, you can get it [here](https://git-scm.com/downloads).
1. Download and install the free [Visual Studio Code](https://code.visualstudio.com/) by Microsoft.
2. Open VS Code and go to the Extensions manager (the icon with the stacked blocks in the left bar)
3. Search for `platformio ide` and install the PlatformIO extension
4. Download the pv_display source code by executing `git clone https://github.com/MoritzLerch/pv_display.git` in some folder. Alternatively fork the project first and download it from your fork. (But then you know what you are doing ^^)
5. Go to `File -> Open Folder` and open the root pv_display folder (the one that contains `platformio.ini`, _NOT_ the `src` folder)


### Modifying of the config files
1. In VS Code, fold out the folder `include`.
2. Rename the two files `example-config.h` to `config.h` _AND_ `example-secrets.h` to `secrets.h`.
3. Open `config.h`. In between the two quotation marks behind POWERWALL_IP_CONFIG add the IP-Address of your Powerwall. (Look for it in your router or use some more advanced tool). The line should now look something like this: `#define POWERWALL_IP_CONFIG "192.168.1.9"`
4. Save the file.
5. Open `secrets.h`. Go to step 6 ;-)
6. Behind `WIFI_SSID_SECRETS` add your WiFi SSID (network name) between the two quotation marks. Then add your wifi password in the quotation marks behind `WIFI_PASSWORD_SECRETS`. (Note: The clients in the wireless network have to communicate to the Powerwall to make the display work.)
7. Between the following quotation marks add your Tesla credentials as usual (`TESLA_EMAIL` --> email; `TESLA_PASSWORD` --> password). These are the same credentials you log in with on the Powerwalls WebUI (`http://IP-POWERWALL`).
8. Save the file.
9. You're done configuring the config files. Get yourself a drink, it's getting a little bit more nerve-wracking now.


### Compilation guide (PlatformIO)
1. In the blue bottom bar, hit the checkmark to compile the project or the arrow pointing right to compile and upload! Good Luck!
2. Watch PlatformIO do it's thing.
3. After the compilation your screen should light up and display something. (If it does not, try turning the little potentiometer on the back of the I²C board.)

Success! 