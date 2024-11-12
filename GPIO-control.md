**Controlling the GPIO pins**

The GPIO pins on the RoboQuest Raspberry Pi HAT are controlled by the ROS framework. There are five pins available and each can be configured as an input or an output. Any pins configured as inputs are continuously polled and their current state made available. For output pins, their state can be set at run-time by the user. The configuration of the pins, as input or output, can be set, repeatedly, at run-time by the user.

### Available pins

There are five pins available. On the HAT they are labeled as:
* GPIO6
* GPIO16
* GPIO19
* GPIO20
* GPIO26
Bear in mind that these are BCM numbers, not the physical pin numbers.

### ROS topics
To configure the pins as input or output and to set the state of the output pins, the topic is /gpio_output and the interface to publish onto that topic is GPIOOutput. The definition of the GPIOOutput interface is:
