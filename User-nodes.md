**Design for user ROS nodes**

Related to [rq_core Issue 76](https://github.com/billmania/roboquest_core/issues/76) a mechanism is added to the rq_core image which allows the user to add one or more ROS nodes to the rq_core container, without requiring a rebuild of the rq_image.

## Requirements

1. The user ROS node is written in Python 3.9
1. The nodes uses ROS2 Humble
1. The node can publish or subscribe to a single topic OR implement a single callable service
1. The node can use only the ROS2 Humble interface types:
    1. int
    1. float
    1. string
    1. bool

## Deployment

The Python ROS node is placed on the robot's filesystem in the /opt/persist/nodes directory and must NOT be marked executable.
A launch file named user_nodes.launch.py is placed in the /opt/persist/nodes directory. It uses the [ROS2 launch file tutorial](https://roboticscasual.com/tutorial-ros2-launch-files-all-you-need-to-know/) as a reference.