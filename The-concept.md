# The concept

The Pranktool stores files that describe what it should type on its simulated keyboard.
You can edit these files and upload new ones to fit your needs.

## Payloads

The scripts that tell the Pranktool what to type are called "payloads". They can consist of multiple files that are saved together as one "payload".


A simple payload script could look like this:
```
WIN R
STRING notepad.exe
ENTER
DELAY 1000
STRING Hello, world!
```
Which opens a new text document in notepad on windows and writes "Hello, world!" into it.

You can run these payloads by pressing a button on the Pranktool or through the Website