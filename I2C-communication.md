## Communicating with external I²C devices

This design is implemented in [rq_core v24](https://github.com/billmania/roboquest_core/labels/v24)

Create a new class named RQI2CComms. This class provides a few capabilities:

* initialize and cleanup a bus based on the bus ID
  * smbus2.SMBus
* write to an I²C device based on bus ID and device ID
  * write_i2c_block_data
  * write_byte_data
* read from an I²C device based on bus ID and device ID

Upon startup of the rq_core container, it will execute the following steps:

1. read the configuration file /opt/persist/i2c/i2c.yaml, if it exists.
1. add the parameters from i2c.yaml to the rq_core launch file.