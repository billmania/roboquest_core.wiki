**Communicating with external I²C devices**

This design will be implemented in [rq_core v24](https://github.com/billmania/roboquest_core/labels/v24)

Create a new class named RQI2CComms. This class will provide a few capabilities:

* initialize and cleanup a bus based on the bus ID
  * smbus2.SMBus
* write to an I²C based on bus ID and device ID
  * write_i2c_block_data
  * write_byte_data
* read from an I²C device based on bus ID and device ID

** Supporting specific devices **

Support for a specific device will be implemented via a few components.

* The directory /opt/persist/i2c
* A Python module which uses the RQI2CComms class to communicate with the device
* A configuration file mapping file names in /opt/persist/i2c to the class name for the device
* A template for the I2C device Python module

Upon startup of the rq_core container, it will execute the following steps:

1. read the configuration file /opt/persist/i2c/i2c_configuration.json
1. copy the files mentioned in the configuration file from /opt/persist/i2c to the container's file space
1. in the RQManage object, instantiate an object for each class in the configuration
1. in the RQManage main method's loop, execute each i2c object's run method