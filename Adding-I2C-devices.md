# Adding I2C devices

## Reserved device IDs

There are two buses available on the Roboquest HAT: 1 and 6. On bus 1, the device ID 64 is reserved. On bus 6, the device ID 83 (0x53) is reserved. Device ID 64 is the servo controller and it's hard-wired to bus 1. Device ID 83 (0x53) is the motor controller. By default, it's wired to the I2C6 connector for bus 6.

## Electrical power for I2C devices

Both I2C1 and I2C6 include a VCC pin. VCC in I2C1 is always powered when the HAT is powered. VCC in I2C6 is controlled by the set_motors attribute in the Control ROS interface, ie. by using the **/control_hat** ROS service and assigning the set_motors attribute the value "ON".

## Connecting more devices

This feature is provided by rq_core v24. There is a [list](https://github.com/billmania/roboquest_addons/issues/5) of sample devices.

The default configuration for the robot has the motor controller wired to the I2C6 connector on the HAT. In order to add more I2C devices, the motor controller cable must first be moved over to the I2C1 connector on the HAT, in order to free the I2C6 connector and bus for the new devices. Two changes are required to make this happen:

1. Place the file i2c.yaml in /opt/persist/i2c on the robot
1. Move the motor controller I2C wire to connector I2C1

The content of the new i2c.yaml file is:
```
/**:
  ros__parameters:
    servos_i2c_bus_id: 1
    motors_i2c_bus_id: 1
```
Once this change is made, there won't be any I2C devices on bus 6, so all I2C device IDs will be available.