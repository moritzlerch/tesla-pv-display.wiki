# This wiki-page shows and explains different screens.

### Listed screens:
- [main information screen](#main-information-screen)
    - API request indicator 
- [welcome screen](#welcome-screen)
- [connecting wifi screen](#connecting-wifi-screen)
    - connecting
    - wifi connection success
    - wifi connection failed
- [wifi client details screen](#wifi-client-details-screen)


## Main Information Screen
<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_informationScreen.svg" height=100px alt="screen-information">
<br><br>

This is the screen you will see most of the time.
What you can see:
- State of Charge (SOC for short) in the top row. This shows how much percent the powerwall is currently charged. 
- The four power flow values in the lower two rows. There are grid, home, solar and battery. This shows how much energy is flowing currently.
    - Some values might be negative, but you might be supplying or obtaining power from/to the grid. The same goes for battery power.<br>
    - The code is requesting the raw values from the Powerwall API and doesn't do any correction (e.g. you might have -30W solar power in the night).
    - If some power flow is greater than ±10kW there will be unit conversion from W to kW.
- An API request indicator is displayed in the upper right corner. More information in the [next section](#api-request-indicator).

### API request indicator:
| Indicator appearance | Explanation |
|---|---|
| <div align="center"><img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/0201_customChar_requestState_gettingAuthToken.svg" height=40px alt="api-rq-indic-get-auth"></div> | Currently requesting new auth token |
| <div align="center"><img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/0201_customChar_requestState_gettingSOC.svg" height=40px alt="api-rq-indic-get-soc"></div> | Currently getting the SOC |
| <div align="center"><img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/0201_customChar_requestState_gettingPowerFlows.svg" height=40px alt="api-rq-indic-get-pwr-fl"></div> | Currently getting the four power flows |
| <div align="center"><img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/0201_customChar_requestState_connectionIssue.svg" height=40px alt="api-rq-indic-conn-issue"></div> | Could not connect to WiFi! |


## Welcome Screen
<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_welcomeScreen.svg" height=100px alt="screen-information">

This screen is displayed right after you supply power to the ESP8266. To make you happy, it shows you a great welcome message. 👾

## Connecting WiFi Screen

### Connecting:

<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_connectingWifiScreen.svg" height=100px alt="screen-information">

[Description]

<br>

### WiFi connection success:

<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_wifiConnectionSuccessScreen.svg" height=100px alt="screen-information">

[Description]

<br>

### WiFi connection failed:

Part 1:<br>
<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_wifiConnectionFailedScreen_p1.svg" height=100px alt="screen-information">

Part 2:<br>
<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_wifiConnectionFailedScreen_p2.svg" height=100px alt="screen-information">

[Description]

<br>

## WiFi Client Details Screen

<img src="https://github.com/MoritzLerch/pv_display/blob/master/assets/screens/2004_wifiClientDetailsScreen.svg" height=100px alt="screen-information">

[Description]