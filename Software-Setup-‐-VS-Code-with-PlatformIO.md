# Software Setup - VS Code with PlatformIO

This page provides instructions on setting up VS Code with PlatformIO for ESP32 and OLED display development.

## 1. Install VS Code

* Download and install VS Code: \[https://code.visualstudio.com/](https://code.visualstudio.com/)

## 2. Install PlatformIO IDE Extension

* Open VS Code.
* Go to Extensions and search for "PlatformIO IDE".
* Install the extension and restart VS Code.

## 3. Create a New Project

* Click the PlatformIO icon on the Activity Bar.
* Click "New Project".
* Enter a Project Name.
* Select your ESP32 board.
* Select "Arduino" as the framework.
* Click "Finish".

## 4. Install Libraries

* In the PlatformIO sidebar, go to "Libraries".
* Search for "Adafruit SH110X" and install it.
* Search for "Adafruit GFX Library" and install it.

## 5. Configure `platformio.ini`

* Modify the `platformio.ini` file:

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
monitor_port = COM[Your COM Port] # Replace with your COM port