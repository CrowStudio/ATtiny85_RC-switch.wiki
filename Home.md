##Welcome to the RC-switch wiki!
The RC-switch reads the PWM-signal on channel one's pin (throtlle) from a OrangeRx R615 receiver.
It's main function of the switch is to work as a polarity switch for a DC-motor controlled with a electrical speed controller (ESC) that has no reverse. 
I have programmed my Spektrum DX7 radio's throttle stick to have zero speed in the centre and forward speed both up and down. 
The main function of the ATtiny85 will check the position of the throttle stick and do the following:
When I move the stick up, the motor will go into forward motion, and when I move the stick back to the centre - 1500 µs - the motor stops. 
Once the stick's position will go below 1480 µs the switch will change the polarity of the motor and it will go into reverse motion, when it comes back to centre the motor once again stops. 
If I then again move the stick's position above 1520 µs the switch will change the polarity back to it's origin and the motor will once again go into forward motion.



