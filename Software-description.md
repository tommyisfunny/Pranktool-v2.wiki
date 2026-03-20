
### Main page

#### Settings

The settings can be saved clicking the "*Save settings*" Button.
| Setting | Description | Default |
|----|----|----|
| Autostart | Selects a payload to be automaticly executed after the Pranktool is inserted | OFF |
| Button 1 - 4 | Selects a payload to be executed if one of the corresponding Buttons is pressed | - |
| Delay multiplier | Multiplies all delays in payloads with the given factor. Usefull for slow computers | 1 |
| WLAN name | The SSID of the WLAN network. Applies after reactivating WLAN. | Pranktool |
| WLAN password | The password of the WLAN network. At least 8 letters. Leave blank for an open network. Applies after reactivating WLAN. | *empty (no password)* |
| Hide WLAN | Specifies if the WLAN network shoul be hidden. Applies after reactivating WLAN. | Disabled |
| WLAN on boot | When enabled automaticly activates WLAN after power up | Enabled |
| Enable LEDS | LEDs won't light up when disabled. Usefull for more stealthy operation | Enabled |

#### Available payloads

This List shows all payloads that are saved on the Pranktool. You have four options:
| Button | Action |
|----|----|
| Edit | Enters the [payload editor](#payload-editor). |
| Run | Executes the payload. |
| Clone | Creates a copy of the payload under a new name | 
| Delete | Removes the payload from the Pranktool. Asks for confirmation. |

#### New payload

Gives you the option to create a new payload. Enter the name of the new payload in the dialog. Automatically redirects you to the [payload editor](#payload-editor).

#### Update firmware

The firmware and file system content versions are listed here

Clicking the update button redirects to the [ElegantOTA update page](#firmware-update-page).

### Payload editor

The payload editor allows you to edit payloads and its files.

#### File list

All files that belong to this payload are listed here.
| Button | Action |
|----|----|
| Edit | Loads the content of the file into the [text area below](#edit-area) for editing. *Make shure to save the current file if modified!* |
| Delete | Removes the file from the Pranktool. ***Does not ask for confirmation!*** |

#### Other buttons

| Button | Action |
|----|----|
| Upload new file | Uploads a new file to this payload. |
| Save | Saves the changes made to the current file. |
| Run | Executes the payload (the <payload_name>.dd file). |
| Back | Returns to the [Main page](#main-page). *Make shure to save the current file if modified!* |

#### Edit Area

Modify the contents of files here.

### Firmware Update page

The Pranktool uses the ElegantOTA library for updating firmware. How to do firmware updates is descriped [here](https://github.com/tommyisfunny/Pranktool-v2/wiki/Using-the-Pranktool#updating-the-firmware).

| Option | Purpose |
|----|----| 
| Select File | Select the update file here. *Make shure to select the correct [OTA Mode](#ota-mode) first!* |
| OTA Mode | Selects whether to update the firmware or the filesystem. *Refer to [How to Update](https://github.com/tommyisfunny/Pranktool-v2/wiki/Using-the-Pranktool#updating-the-firmware) to select the right one.* |
| Dark UI | Selects between darkmode and ligthmode (only on the update page). ***Keep this setting enabled to prevent damage to your eyes!*** |
