# Welcome to the pv_display wiki! Great to see you here! ;-)

If you stumble across any bugs, feel free to leave an issue or even better - a pull request. 🙂 

Unless noted otherwise, all information applies to the [latest release](https://github.com/MoritzLerch/pv_display/releases).

## Quick start guide:
**Example hardware requirements:**
* ESP8266 (D1 Mini)
* I²C-LCD-Display with 4x20 characters (HD44780 2004 with I²C Backpack)
* 4 Breadboard jumper wires (Dupont, Female-Female)
* a soldering iron (if I²C backpack or pin headers on the D1 Mini are not soldered, you can get both presoldered!)

***

**1. Electronics:**

Doing the electronics is very easy here, because we're using the I²C Backpack on the Display. In case the I²C board is not already presoldered to the actual display, solder it! Same goes for the Pin headers. Then you just have to connect everything with the dupont cables like shown in this table:

**Pins to be connected:**
| I²C Backpack | D1 Mini      | other ESP8266 |
| ------------ | ------------ | ------------- |
| GND          | "G" or "GND" |               |
| VCC          | 5V           |               |
| SDA          | D2           | GPIO4 (SDA)   |
| SCL          | D1           | GPIO5 (SCL)   |
<br>
Result should then look something like this:<br><br>

<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/pictures/electronics01.jpg" width=40% alt="image-electronics"><div style="padding-right:5%"><i>   </i></div><img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/pictures/electronics02.jpg" width=40% alt="image-electronics">


***

**2. Changing config files, compiling and flashing:**

* Please check out [this wiki-page](https://github.com/MoritzLerch/pv_display/wiki/Compiling-code-for-the-PV-Display) for installation instructions!

***

**3. Are you wondering what the display is showing?**

* For more information about different screens [this wiki-page](https://github.com/MoritzLerch/pv_display/wiki/Different-screens) will help.

***

**4. Be happy and stare at your display to watch the power flows. And of course don't get mad about you solar system. 😉**