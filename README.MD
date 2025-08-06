First, a quick note on your request: The SIM900A is a 2G-only module. This means it can only connect to and report on 2G networks (GSM/GPRS). It is not physically capable of connecting to 3G or 4G networks. Therefore, the device will be able to check the signal strength for 2G only, which is the functionality I will be providing. The 2G signal strength reporting (0-31 and 99 for no signal) is correct for the AT+CSQ command.

The immersive document below contains a complete Arduino sketch for your ESP32, which will handle all the logic:

Communicating with the SIM900A module using AT commands.

Interacting with the OLED screen to display status and signal strength.

Handling button presses to cycle through and select different UK networks (Three, EE, O2, Vodafone).

A detailed wiring diagram and a list of all the components you'll need.


* Components List
ESP32 Super Mini C3

SIM900A GSM/GPRS Module: Make sure it has an antenna connected and a working SIM card inserted. Important: This module requires a stable external power supply, typically 5V and at least 2A. Do not power it from the ESP32.

0.96" I2C OLED Display (SSD1306)

Push Button

Jumper Wires

External Power Supply for the SIM900A (5V,2A or higher)

Wiring Diagram
ESP32 Pin

Component Pin

Notes

GPIO17 (TX2)

SIM900A RXD

Communication with SIM900A

GPIO16 (RX2)

SIM900A TXD

Communication with SIM900A

GPIO21 (SDA)

OLED SDA

I2C Data for OLED

GPIO22 (SCL)

OLED SCL

I2C Clock for OLED

3.3V

OLED VCC

Power for OLED

GND

SIM900A GND, OLED GND, Button GND

Ground connections

GPIO5

Button (one side)

Button input

GPIO4

SIM900A PWRKEY

Power toggle pin for the module

** How to Use
Install Libraries: Open the Arduino IDE, go to Sketch -> Include Library -> Manage Libraries.... Search for and install Adafruit GFX and Adafruit SSD1306.

Upload Code: Copy the code provided and upload it to your ESP32.

Power On: Make sure the SIM900A is connected to its dedicated, stable power supply and the antenna is attached. The ESP32 can be powered via its USB port.

Initial Screen: The OLED will show "Signal Checker Initializing..." as the ESP32 powers on the SIM900A. This may take a few seconds.

** Button Functionality:

The device will start by trying to find a network automatically.

Pressing the button will cycle through the predefined UK networks (Three, EE, O2, Vodafone).

The OLED will display "Selecting Network..." and then show the new network name.

The device will then display the signal strength for the selected network.

** Signal Strength Reading:

The screen will show the CSQ value (a raw value from 0 to 31, or 99 for no signal) and a human-readable dBm value.

The code will refresh the signal strength reading every 10 seconds.
