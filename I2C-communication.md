**Communicating with external I²C devices**

This design will be implemented in 
Create a new class named I2CComms. This class will provide a few capabilities:

* initialize and cleanup a bus based on the bus ID
  * smbus2.SMBus
* write to an I²C based on bus ID and device ID
  * write_i2c_block_data
  * write_byte_data
* read from an I²C device based on bus ID and device ID