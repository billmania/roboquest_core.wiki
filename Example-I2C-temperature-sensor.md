# Adding a node for an I2C temperature sensor

As of rq_core v24 it is possible to add I2C devices to the Roboquest application. There are several steps required and described in this page.

1. Move the motor controller I2C cable
    1. See [Adding I2C devices](https://github.com/billmania/roboquest_core/wiki/Adding-I2C-devices)
1. Adjust the Roboquest I2C configuration
1. Install the needed Python modules
    1. Use a docker container
    1. Use the Roboquest User Node facility
1. Run the example ROS node
1. Integrate the temperature measurements with the Roboquest UI