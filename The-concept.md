The Pranktool is a device to simulate keystrokes on a computer (or any device that can handle a USB keyboard). It pluggs into a USB port and pretends to be a keyboard, just that it can type much faster than a human. its suitable for pentesting, for example, or to play a prank on your friends (as the name might suggest).

The Pranktool stores files that describe what keystrokes it should send to the computer.
These scripts that tell the Pranktool what to type are called "payloads". They can consist of multiple files that are saved together as one "payload". You can edit these files and upload new ones to fit your needs.

A simple payload script could look like this:
```
WIN R
STRING notepad.exe
ENTER
DELAY 1000
STRING Hello, world!
```
Which opens a new text document in notepad on windows and writes "Hello, world!" into it.

Refer to the [Script language description](https://github.com/tommyisfunny/Pranktool-v2/wiki/Script-language-description) for available commands.

You can [run these payloads](https://github.com/tommyisfunny/Pranktool-v2/wiki/Using-the-Pranktool#running-payloads) by pressing a button on the Pranktool or through the website.
You can [edit them]() in the editor.