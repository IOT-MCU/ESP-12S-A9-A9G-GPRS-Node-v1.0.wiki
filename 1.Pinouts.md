# Pinouts
![](https://github.com/IOT-MCU/ESP-12S-A9-A9G-GPRS-Node-v1.0/blob/master/picture/ESP-12S%20A9%20A9G%20GPRS%20Node%20v1.0_1.JPG)

![](https://github.com/IOT-MCU/ESP-12S-A9-A9G-GPRS-Node-v1.0/blob/master/picture/ESP-12S_A9_A9G_GPRS_Node_v1.0_PINOUT.jpg)
## Power Pins
**3V3** -this is the output from the 3.3V regulator, it can supply 600mA peak<br>
**GND** -this is the common ground for all power and logic<br>
**BAT** -this is the positive voltage to/from the JST jack for the Lipoly battery<br>
**USB** -Upload the code/debug or charge<br>

## Logic pins
This is the general purpose I/O pin set for the ESP8266. All logic is 3.3V<br>
**GPIO5** - GPIO #5, also the I2C (Wire) clock pin and Interrupt #5<br>
**GPIO4** - GPIO #4, also the I2C (Wire) data pin and Interrupt #4<br>
**GPIO0** - GPIO #0, also Interrupt #0<br>
**ADC** -Analog input(3.3v max),have add the Voltage divider resistor <br>
**GPIO13** -GPIO #13, also the Interrupt #13<br>

## Cellular Module A9/A9G
**IO26** -LOW POWER Wake indicate,50ms high level<br>
**HRXD** -A9/A9G firmware update pin<br>
**HTXD** -A9/A9G firmware update pin<br>
**Nano SIM** - Nano SIM Card holder<br>
**GSM** - GSM Antenna connector<br>
**GPS** - GPS Antenna connector<br>

Here's a few pins of ESP8266 that are used to control the A9/A9G. It uses SoftwareSerial to communicate with the ESP8266.
**GPIO14** -Connect to the A9/A9G TXD (data out from A9/A9G to ESP)<br>
**GPIO12** -Connect to the A9/A9G RXD (data out from ESP to A9/A9G)<br>
**GPIO16** -Connect to the A9/A9G PWERKEY, power on the A9/A9G<br>
**GPIO15** -RESET, Power off the A9/A9G<br>
**GPIO2** -Connect to the A9/A9G IO25, Low power control, Low level actice<br>
**GPIO13** -Default connect to the A9/A9G IO26 by Jumper. LOW POWER Wake indicate,50ms high level<br>
## LEDs
**NET** -NET LED will blink in blue let you know the status of the cellular connection<br>
**STA** -STA LED will blink in blue let you know the status after get the GPS information<br>
