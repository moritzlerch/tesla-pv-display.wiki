# Welcome to the pv_display wiki! Great to see you here! ;-)

If you stumble across any bugs, feel free to leave an issue or even better - a pull request. 🙂 

Unless noted otherwise, all information applies to the [latest release](https://github.com/MoritzLerch/pv_display/releases).

## Quick start guide:
**Example hardware requirements:**
* ESP8266 (D1 Mini)
* I²C-LCD-Display with 4x20 characters (HD44780 2004 with I²C Backpack)
* 4 Breadboard jumper wires

***

**1. Electronics:**

[Description]

Pins to be connected:
| I²C Backpack | D1 Mini      | other ESP8266 |
| ------------ | ------------ | ------------- |
| GND          | "G" or "GND" |               |
| VCC          | 5V           |               |
| SDA          | D2           | GPIO4 (SDA)   |
| SCL          | D1           | GPIO5 (SCL)   |



***

**2. Changing config files, compiling and flashing:**

* Please check out [this wiki-page](https://github.com/MoritzLerch/pv_display/wiki/Compiling-code-for-the-PV-Display) for installation instructions!

***

**3. Are you wondering what the display is showing?**

* For more information about different screens [this wiki-page](https://github.com/MoritzLerch/pv_display/wiki/Different-screens) will help.

***

**4. Be happy and stare at your display to watch the power flows. And of course don't get mad about you solar system. 😉**