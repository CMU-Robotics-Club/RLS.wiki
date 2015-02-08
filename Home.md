# Hardware

* 5m LED Strip - [Adafruit NeoPixel Digital RGB LED Strip - Black 30 LED](http://www.adafruit.com/products/1460)

* Logo LED - [NeoPixel Stick 8x WS2812 5050 RGB LED](http://www.adafruit.com/products/1426)

* Arduino Mega

* Arduino Ethernet Shield

* [5V 10A Power Supply](http://www.adafruit.com/products/658) 


# Software

RLS polls for changes in either the strip or logo channel and changes the values of the LEDs accordingly.  After a set timeout time has elapsed since the last channel write, the LEDs change back to a set lower intensity default color.

To compile the code you must have the [ArduinoRC library](https://github.com/CMU-Robotics-Club/arduinorc) and [Adafruit NeoPixel Library](https://github.com/adafruit/Adafruit_NeoPixel) installed.

The device is netreg'd for CMU's network under the RC account as `rls0`.  