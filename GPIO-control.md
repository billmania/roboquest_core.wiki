**Controlling the GPIO pins**

This functionality is implemented in [rq_core v24](https://github.com/billmania/roboquest_core/labels/v24) of the rq_core image.

The GPIO pins on the RoboQuest Raspberry Pi HAT are controlled by the ROS framework. There are five pins available and each can be configured as an input or an output. Any pins configured as inputs are continuously polled and their current state made available. For output pins, their state can be set at run-time by the user. The configuration of the pins, as input or output, can be set, repeatedly, at run-time by the user.

### Available pins

There are five pins available. On the HAT they are labeled as:
* GPIO6
* GPIO16
* GPIO19
* GPIO20
* GPIO26

Bear in mind these are BCM numbers, not the physical pin numbers on the Raspberry Pi.

## ROS topics

### Configuring and outputs

To configure the pins as input or output and to set the state of the output pins, the topic is /gpio_output and the interface to publish onto that topic is GPIOOutput. The attributes of the GPIOOutput interface are:

```
std_msgs/Header header

#
# Configure GPIO pins as idle, input, or output and set the state of
# the outputs.
#
# When the _direction attribute is set to UNUSED or to INPUT, the
# corresponding _state attribute is ignored.
#

uint8 LOW=0 # must equal RPi.GPIO.LOW
uint8 HIGH=1 # must equal RPi.GPIO.HIGH
uint8 INPUT=0
uint8 OUTPUT=1
uint8 UNUSED=255

#
# The following attributes have their unique part taken from
# the rq_gpio_user.USER_GPIO_PIN class.
#
# These attributes can only be assigned INPUT, OUTPUT, or UNUSED.
#
uint8 gpio6_direction 255
uint8 gpio16_direction 255
uint8 gpio19_direction 255
uint8 gpio20_direction 255
uint8 gpio26_direction 255

#
# These attributes can only be assigned LOW or HIGH.
#
uint8 gpio6_state 0
uint8 gpio16_state 0
uint8 gpio19_state 0
uint8 gpio20_state 0
uint8 gpio26_state 0
```

### Inputs

After configuring at least one pin as an input, the robot will publish the state of each pin onto the /gpio_input topic using the GPIOInput interface. The attributes of the GPIOInput interface are:

```
std_msgs/Header header

#
# Current state read from the GPIO pin.
#

uint8 LOW=0 # must equal RPi.GPIO.LOW
uint8 HIGH=1 # must equal RPi.GPIO.HIGH
uint8 NOT_AN_INPUT=255

#
# The following attributes take their name from
# the rq_gpio_user.USER_GPIO_PIN class.
#
# These attributes can only be assigned LOW, HIGH, or NOT_AN_INPUT.
#
uint8 gpio6 255
uint8 gpio16 255
uint8 gpio19 255
uint8 gpio20 255
uint8 gpio26 255
```