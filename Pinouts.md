# Pinouts
![](https://github.com/IOT-MCU/ESP-12S-A9-A9G-GPRS-Node-v1.0/blob/master/picture/ESP-12S%20A9%20A9G%20GPRS%20Node%20v1.0_1.JPG)

![](https://github.com/IOT-MCU/ESP-12S-A9-A9G-GPRS-Node-v1.0/blob/master/picture/ESP-12S_A9_A9G_GPRS_Node_v1.0_PINOUT.jpg)
## Power Pins
**3V3** -this is the output from the 3.3V regulator, it can supply 600mA peak
**GND** -this is the common ground for all power and logic
**BAT** -this is the positive voltage to/from the JST jack for the Lipoly battery
**USB** -Upload the code/debug or charge

## Logic pins
This is the general purpose I/O pin set for the ESP8266. All logic is 3.3V
**GPIO5** - GPIO #5, also the I2C (Wire) clock pin and Interrupt #5
**GPIO4** - GPIO #4, also the I2C (Wire) data pin and Interrupt #4
**GPIO0** - GPIO #0, also Interrupt #0
**ADC** -Analog input(3.3v max),have add the Voltage divider resistor 
**GPIO13** -GPIO #13, also the Interrupt #13

## Cellular Module A9/A9G
**IO26** -LOW POWER Wake indicate,50ms high level
**HRXD** -A9/A9G firmware update pin
**HTXD** -A9/A9G firmware update pin
**Nano SIM** - Nano SIM Card holder
**GSM** - GSM Antenna connector
**GPS** - GPS Antenna connector

Here's a few pins of ESP8266 that are used to control the A9/A9G. It uses SoftwareSerial to communicate with the ESP8266.
**GPIO14** -Connect to the A9/A9G TXD (data out from A9/A9G to ESP).
**GPIO12** -Connect to the A9/A9G RXD (data out from ESP to A9/A9G).
**GPIO16** -Connect to the A9/A9G PWERKEY, power on the A9/A9G
**GPIO15** -RESET, Power off the A9/A9G
**GPIO2** -Connect to the A9/A9G IO25, Low power control, Low level actice
**GPIO13** -Default connect to the A9/A9G IO26 by Jumper. LOW POWER Wake indicate,50ms high level
## LEDs
**NET** -NET LED will blink in blue let you know the status of the cellular connection
**STA** -STA LED will blink in blue let you know the status after get the GPS information
