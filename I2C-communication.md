## Communicating with external I²C devices

This design will be implemented in [rq_core v24](https://github.com/billmania/roboquest_core/labels/v24)

Create a new class named RQI2CComms. This class will provide a few capabilities:

* initialize and cleanup a bus based on the bus ID
  * smbus2.SMBus
* write to an I²C based on bus ID and device ID
  * write_i2c_block_data
  * write_byte_data
* read from an I²C device based on bus ID and device ID

## Supporting specific devices

Support for a specific device will be implemented via a few components.

* The directory /opt/persist/i2c, created by the user when installing the Python module(s).
* One or more Python modules which use the RQI2CComms class to communicate with one or more devices. Each module contains exactly one class. The class name is in the module's file name, ie. /opt/persist/i2c/MyDevice.py contains "class MyDevice". The one class can manage one or more I2C devices.
* A template for the I2C device Python module, named rq_i2c_template.py

Upon startup of the rq_core container, it will execute the following steps:

1. read the configuration file /opt/persist/i2c/i2c_configuration.json
1. copy the files mentioned in the configuration file from /opt/persist/i2c to the container's file space
1. in the RQManage object, instantiate an object for each class in the configuration
1. in the RQManage main method's loop, execute each i2c object's run_once method

## Template design

1. the __init__ method will initialize the object, but not do anything with the I2C bus
1. the setup method will be executed once, by RQManage, after the I2C bus itself has been initialized
1. the run_once method will be executed once on each pass through the RQManage loop
1. the cleanup method will be called once, when the RQManage shutdown process starts and before the I2C bus is shutdown