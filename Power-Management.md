# Battery + USB Power
You must have a Lipoly/LiIon battery plugged in at all times for using the ESP-12S A9/A9G GPRS Node.
This is because the cellular module cannot run off of 3.3V, and it has thin but common spikes of an amp or two when connecting/sending data on the cellular network.We power the cellular module direct from the lipoly battery. If not plugged the battery, the board will reset or can not power on the A9/A9G.
