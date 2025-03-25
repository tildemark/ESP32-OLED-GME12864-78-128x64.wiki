# Wokwi VS Code Extension

This page explains how to integrate Wokwi with VS Code for ESP32 and OLED display development.

**Important Note:** As of right now, there is no official Wokwi extension for VS Code. Therefore, this page will explain how to use Wokwi effectively with VS Code, and will be updated if an official extension becomes available.

## Using Wokwi with VS Code

While a direct Wokwi extension is not available for VS Code, you can still integrate Wokwi into your development process. Here's how:

1.  **Develop in VS Code:**

    * Use VS Code with PlatformIO for your ESP32 code development.
    * This provides a robust environment for coding, library management, and compiling.

2.  **Configure `wokwi.toml`:**

    * In the root of your project files, you'll find a `wokwi.toml` file.
    * This file contains settings for Wokwi integration.
    * **Important:** You'll need to update the `firmware` and `elf` paths in this file to match your project's build output.
    * **How to Find the Paths:**
        * Build your project in VS Code (Ctrl+Alt+B).
        * In the terminal output, look for a line similar to: `Building .pio\build\esp32dev\firmware.bin`.
        * Copy the path (`.pio\build\esp32dev\firmware.bin` in this example).
        * Paste this path into the `firmware` line in your `wokwi.toml` file.
        * For the `elf` path, paste the same path but change the extension from `.bin` to `.elf`.
        * Your `wokwi.toml` should look similar to:

        ```toml
        [wokwi]
        version = 1
        firmware = '.pio\build\esp32dev\firmware.bin'
        elf = '.pio\build\esp32dev\firmware.elf'
        ```

3.  **Simulate in Wokwi (Web-Based):**

    * Wokwi is primarily a web-based simulator. Therefore, you'll use your web browser to simulate your circuits.
    * Copy your code from the `src/main.cpp` file in the root of this project's repository.
    * Paste it into the Wokwi code editor.
    * Upload the `diagram.json` file from the root of this project's repository to represent your hardware setup, following the instructions on the "Wokwi Simulation" Wiki page.
    * Add any required libraries to Wokwi's `libraries` folder by uploading them, also following the instructions on the "Wokwi Simulation" Wiki page.

4.  **Iterate and Debug:**

    * Use Wokwi to test your code and circuit.
    * Make necessary code or circuit adjustments in VS Code.
    * Rebuild the project and update `wokwi.toml` again if needed.
    * Repeat the copy-paste process to Wokwi for further testing.

## Future Wokwi VS Code Extension (If Available)

If a Wokwi VS Code extension is released in the future, this section will be updated with installation and usage instructions.

* **Installation:**
    * (Placeholder for future installation instructions)
* **Usage:**
    * (Placeholder for future usage instructions)

## Benefits of Using Wokwi

* **Visual Simulation:** Wokwi provides a visual representation of your circuit, making it easier to understand and debug.
* **Interactive Testing:** You can interact with your circuit in real-time, simulating button presses, sensor inputs, and other events.
* **Library Support:** Wokwi supports many popular Arduino and ESP32 libraries.
* **Collaborative Development:** You can share your Wokwi projects with others.

## Notes

* Keep your VS Code environment and Wokwi project synchronized.
* Refer to the Wokwi documentation for detailed information on creating `diagram.json` files and using Wokwi features.
* This page will be updated if a Wokwi VS Code extension becomes available.