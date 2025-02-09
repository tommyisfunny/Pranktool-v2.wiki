
The Pranktool uses a ESP32-S2 module on a custom PCB.
It has 4 LEDs and 8 buttons:

## LEDS

| Name | Color | Purpose |
|----|----|----|
| USER | Orange | Controlable by the user (Not working for unknown reason) |
| OK | Green | Indicates that a script is running
| WLAN | Blue | Indicates if WLAN is active|
| ERR | Red | Indicates an error while executing a payload |

## Buttons

| Name | Purpose |
|----|----|
| RST | Restarts the Pranktool |
| BOOT | Is used to upload new firmware through the serial interface. Not used normaly. |
| SETUP | Activates / Deactivates WLAN |
| DARUN | When pressed disables automatic payload execution after the pranktool is plugged in |
| B1 - B4 | Executes the corresponding payload as configured in the settings |
