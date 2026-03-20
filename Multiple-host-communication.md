# Multiple host communication

For example, *ros2 topic list* on one host doesn't see the topics published from a different host. Another is *rqt_image_view* doesn't display camera frames published from a different host.

## More background

[ROS2 network troubleshooting](https://docs.clearpathrobotics.com/docs/ros/networking/network_troubleshooting/overview)

## Troubleshooting steps

## 0. Setup a test publisher on the robot
```
export ROS_DOMAIN_ID=99
ros2 topic pub -r 1 -n troubleshoot /troubleshoot std_msgs/msg/String '{"data":"troubleshooting"}'
```

## 1. Network Layer

**Both hosts must be on the same subnet with multicast enabled.**

- On each of the robot and RQ-Terminal, delete any duplicate routes
- Verify they can ping each other by IP
- Verify the ubuntu package **ros-humble-ros2multicast** is installed
- Verify multicast works bidrectionally between two  hosts
  - `ros2 multicast receive`
  - `ros2 multicast send`
  - if the ros2 test fails, install the ubuntu package **sockperf** and then try:
    - on the robot `sockperf server -i 224.18.7.81 -p 5001`
    - on the Terminal `sockperf ping-pong -i 224.18.7.81 -p 5001 -m 16384 -t 10 --pps=max`
  - if sockperf reports a failure
    - `tcpdump -i <INTERFACE> -qtp '(ether multicast)'`
    - `tcpdump -v igmp`
- Firewall: UDP ports 7400–7500 must be open bidirectionally (DDS discovery uses 7400 for SPDP). Also TCP/UDP for user traffic, typically 7412+ depending on participant count

## 2. Display topics with rqt on the RQ-Terminal
1. ssh -p 2468 -X roboquest@\<RQTerminal ip\>
1. source /opt/ros/humble/setup.bash
1. export ROS_DOMAIN_ID=99
1. rqt      # requires ubuntu package **ros-humble-rqt-gui**
