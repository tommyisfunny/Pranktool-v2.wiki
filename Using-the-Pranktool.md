# How to access the configuration website

1. Plug the Pranktool into a USB port.
2. Press the **[SETUP](https://github.com/tommyisfunny/Pranktool-v2/wiki/Hardware-description#buttons)** button if **[WLAN on boot](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#settings)** isn't enabled
3. The blue LED should light up if **[Enable LED's](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#settings)** is enabled
4. Connect to the WLAN Network. Default name is "*Pranktool*"
5. Enter the Pranktools IP-address *192.168.4.1* into your browser. There can be problems accessing the website if your device is also connected to a different network, for example through an Ethernet cable.

# Running payloads

Running a payload will always try to run the script named <payload_name>.dd in the [payload's files](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#file-list), so you need to name the file accordingly for your payload to work.

You can run payloads by pressing one of the [physical buttons](https://github.com/tommyisfunny/Pranktool-v2/wiki/Hardware-description#buttons) B1 - B4 on the Pranktool after you assigned a payload to this button in the [settings](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#settings).

You can also run a payload from the [Available payloads list](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#available-payloads) on the [Main page](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#main-page) or from the [Payload editor](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#payload-editor).

# Updating the firmware

1. On the [Main page](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#main-page), click on the [update button](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#update-firmware).

2. if you got a **firmware_vx.x.x.bin** (firmware.bin in earlier versions) file:

2.1. Select *"firmware"* as [OTA Mode](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#firmware-update-page).

2.2. Click on the [Select file button](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#firmware-update-page) and select your **firmware_vx.x.x.bin** (firmware.bin in earlier versions) file

2.3. Wait for the file to upload. The Pranktool will restart when the upload finished.

2.4 You maybe need to [reconnect to the Pranktool](#how-to-access-the-configuration-website).

3. if you got a **filesystem_vx.x.x.bin** (littlefs.bin in earlier versions) file:

3.1. Select *"LittleFS/SPIFFS"* as [OTA Mode](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#firmware-update-page).

3.2. Click on the [Select file button](https://github.com/tommyisfunny/Pranktool-v2/wiki/Software-describtion#firmware-update-page) and select your **filesystem_vx.x.x.bin** (littlefs.bin in earlier versions) file

3.3. Wait for the file to upload. The Pranktool will restart when the upload finished.

3.4 You maybe need to [reconnect to the Pranktool](#how-to-access-the-configuration-website).
