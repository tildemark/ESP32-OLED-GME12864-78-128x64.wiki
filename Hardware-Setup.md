# Hardware Setup

This page provides detailed instructions on how to connect your ESP32 to the OLED display.

## Components

* **ESP32 (CH340C, USB Type C):** [Makerlab Electronics](https://www.makerlab-electronics.com/products/type-c-esp32-development-board-30-pins-38-pins?variant=43922035540159)
* **ESP32 Expansion Board (X0R7 Black):** [Makerlab Electronics](https://www.makerlab-electronics.com/products/expansion-board-for-30pin-38pin-esp32-development-board-terminal-block-type?_pos=1&_psq=esp32+expansion+board&_ss=e&_v=1.0)
* **OLED Display 1.3-inch White (GME12864-78):** [Makerlab Electronics](https://www.makerlab-electronics.com/products/oled-0-96-128x64-i2c?_pos=1&_psq=oled+128&_ss=e&_v=1.0)
* **Breadboard:** [Makerlab Electronics](https://www.makerlab-electronics.com/) (Search for "breadboard")
* **Jumper wires (4 pcs, Male to Female):** [Makerlab Electronics](https://www.makerlab-electronics.com/) (Search for "jumper wires")

## Wiring Diagram

![Wiring Diagram](wiring-diagram.jpg)

## Connection Instructions

1.  **Power Configuration:**

    * On the ESP32 expansion board, locate the yellow jumper.
    * Move the jumper from the 3.3V position to the 5V position. This ensures the OLED receives 5V power.
2.  **Wiring:**

    * Place the OLED display on the breadboard.
    * Connect the following pins:

        * ESP32 Expansion Board VCC to OLED VCC
        * ESP32 Expansion Board GND to OLED GND
        * ESP32 Expansion Board D21 to OLED SDA
        * ESP32 Expansion Board D22 to OLED SCL

## Pin Connections

| ESP32 Expansion Board | OLED Display |
| :-------------------- | :----------- |
| VCC                   | VCC          |
| GND                   | GND          |
| D21                   | SDA          |
| D22                   | SCL          |

## Notes

* Ensure all connections are secure.
* Double-check the pin assignments.
* Refer to your ESP32 expansion board documentation for specific pin layouts.