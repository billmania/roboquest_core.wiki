# WiFi Access Point on the robot
The Roboquest robot is able to act as its own WiFi Access Point. This allows the robot to act as a WiFi Access Point so a computer can be connected directly to the robot via a WiFi network, without requiring any other infrastructure.
## Enable on the robot
From the HAT UI screen, look for an Inactive network connection with "roboAP_" at the beginning of its name. Activate that network. This will assign the IP address 192.168.193.1 to the robot.
## Connect the computer
Create a WiFi connection profile on the computer.
1. Use the SSID from the robot, which begins with "roboAP_"
1. Use the password from the robot
1. Set the IP address scheme to manual
1. Assign the address 192.168.193.2, set the netmask to 255.255.255.0, don't set a default gateway
1. Do not set a default route
1. Enable that connection profile