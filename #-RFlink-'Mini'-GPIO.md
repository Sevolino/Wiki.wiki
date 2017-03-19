# RFlink 'Mini' GPIO

Q: Can I use I/O pins to control devices or connect a doorbel or so?
A: Yes, we have assigned a couple of IO pins for generic use.

Q: What GPIO pins can I use and how do I use them?
A: The following pins are available:
Pin 26, 27, 28, 29 are input pins.
RFlink will report the status of these pins as if you are using a RF switch device.
When you short any of these 4 pins to ground a message of a state change is reported.
When you undo the short a new status message is send.
For example:
20;1A;GPIOset;ID=0;SWITCH=0;CMD=ON;
20;1B;GPIOset;ID=0;SWITCH=0;CMD=OFF;
You can use this for example for a wired doorbell switch.

Pin 30, 31, 32, 33, 34, 35, 36, 37, 38, 39 are output pins.
The following manual commands are used to control the pin status. 10;GPIOset;30;0;ON; 10;GPIOset;30;0;OFF;
10;GPIOset;31;0;ON; 10;GPIOset;31;0;OFF;
10;GPIOset;32;0;ON; 10;GPIOset;32;0;OFF;
10;GPIOset;33;0;ON; 10;GPIOset;33;0;OFF;
10;GPIOset;34;0;ON; 10;GPIOset;34;0;OFF;
10;GPIOset;35;0;ON; 10;GPIOset;35;0;OFF;
10;GPIOset;36;0;ON; 10;GPIOset;36;0;OFF;
10;GPIOset;37;0;ON; 10;GPIOset;37;0;OFF;
10;GPIOset;38;0;ON; 10;GPIOset;38;0;OFF;
10;GPIOset;39;0;ON; 10;GPIOset;39;0;OFF;
Setting a PIN to ON will put 5 volts on the pin. You can use this for example to drive a relais or you can connect the IO pins to the buttons of an unsupported remote control
That way you can include remote controls into your home automation solution that you otherwise would not be able to use.

Q: I 