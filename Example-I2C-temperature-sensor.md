# Adding a node for an I2C temperature sensor

As of rq_core v24 it is possible to add I2C devices to the Roboquest application. There are several steps required and described in this page. There are also several technologies which this functionality uses:

1. ubuntu OS
1. docker
1. Python virtual environment

These instructions and functionality are intended not as a turnkey implementation but as an example and a guideline. There is a lot of flexibility available to your specific application and Use Case.

1. Move the motor controller I2C cable and adjust the configuration
    1. See [Adding I2C devices](https://github.com/billmania/roboquest_core/wiki/Adding-I2C-devices)
1. Install the needed Python modules, using only one of the following options
    1. Use the roboquest_addons docker container if the user node requires Python modules which are not part of the rq_core container.
        1. See [Dockerfile.roboquest_addons](https://github.com/billmania/roboquest/blob/main/ros2ws/Dockerfile.roboquest_addons). This Dockerfile includes the necessary Python modules for the MLX90614 temperature sensor, but doesn't run anything by default
        1. Use [dstart.sh](https://github.com/billmania/roboquest_addons/blob/main/scripts/dstart.sh) to start the rq_addons container on the robot. The environment variable ROS_DOMAIN_ID must be adjusted to match your robot.
        1. **source /opt/ros/humble/setup.bash**
        1. **source /usr/src/venv/bin/activate**
    1. Use the Roboquest User Node facility
        1. See [User nodes](https://github.com/billmania/roboquest_core/wiki/User-nodes) for instructions
1. Run the example ROS node
    1. An example ROS node which reads the MLX90614 temperature sensor and publishes its measurements is [MLX90614_node.py](https://github.com/billmania/roboquest_addons/blob/main/roboquest_addons/MLX90614_node.py). If using the docker container, this node can be run from the command line, after step 2id. If using instead the User node facility, add the node to the launch file **user_nodes.launch.py**.
1. Integrate the temperature measurements with the Roboquest UI
    1. The example node **MLX90614.py** publishes a **Float32** interface to the **/temperature** topic. See [Adding a ROS node to Roboquest](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest) for instructions to use that Float32 in a Roboquest UI widget.