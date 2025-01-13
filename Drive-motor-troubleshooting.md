**Drive motor troubleshooting**

How to either prove the functionality of the drive motors or confirm the drive sub-system isn't working correctly.

1. Shutdown the robot
2. Open the robot cover, to see the internal lamps
3. Connect the battery charger and connect the charger to wall power
4. With the external robot power switch in the OFF position, confirm there aren't any illuminated lamps inside the robot
5. Verify the "Ext Power" lamp on the charge control board is illuminated.

    If it's not, verify the wall power outlet has power, re-seat the AC cable in the charger, and verify the inductive coupler. Return to step 1

6. Click the external ON button
7. Verify the three HAT lamps PI 5V, 5V, and 3.3V are all illuminated.

    If one or more lamps are not illuminated, use a multimeter to confirm voltage on the HAT's VIN 15V MAX terminals. Confirm the polarity is correct. Return to step 1.

8. Using the Roboquest browser UI, set the drive motors to OFF
9. Use a multimeter to verify the motor controller DC IN terminals have at least 12 VDC and the polarity is correct
10. Verify the motor controller I2C device 0x53 appears on the Raspberry Pi.

     Use the following commands
```
ssh <robot IP>
i2cdetect -a -y 6
```

11. Using the Roboquest browser UI, set the drive motors to ON
12. Verify the HAT I2C lamp for the motors is illuminated
13. Verify the lamp on the motor controller board is illuminated.
14. Verify the lamp on each motor is illuminated
15. With the drive motors still set to ON, close the RQ UI browser tab
16. Manually command the motors directly, bypassing the RQ UI

    Use the following commands, one at a time
```
ssh <robot IP>
grep ROS_DOMAIN_ID /opt/updater/updater.log        # save the numerical ID
docker exec -it rq_core /bin/bash
source /opt/ros/humble/setup.bash
source install/setup.bash
export ROS_DOMAIN_ID=<ID>

ros2 topic pub /cmd_vel geometry_msgs/msg/TwistStamped '{"twist":{"linear":{"x":50}}}'
# verify the tracks are both spinning forward
ros2 topic pub /cmd_vel geometry_msgs/msg/TwistStamped '{"twist":{"linear":{"x":0}}}'
```
    If one or both tracks are spinning in reverse, shutdown the robot, remove power, and change DIP switch 1 and/or 2 on the motor controller board, as appropriate. Connect and power and start the robot. Return to step 1.

17. Reconnect the browser to the RQ UI
18. Use the RQ UI joystick widget to spin the drive motors
19. Verify each track spins in the correct direction
