# Theory of Operation - Startup

The Roboquest system is started either by applying electrical power to an unpowered robot OR by issuing a Reboot command via the browser user interface.

## How to perform a clean shutdown

To properly (cleanly) shutdown the robot, there are two options. The first is the depress and hold the small power button on the back side of the robot. The second is the use the shutdown button in the configuration settings of the browser UI.

If the robot's battery is depleted, or the large power rocker switch is opened, or if the battery is disconnected, while the robot is powered, that will prevent a clean shutdown.

## Log file examples

Status and information about the Roboquest system is written to a persistent log file on the robot. Some limited information is written to the display on the robot.

When the robot was previously cleanly shutdown and then power is applied, the log file contains the following. Of course, the timestamps will be different. The serial and ROS_DOMAIN_ID will be specific to the robot. The amount of time required to get from applying power to a running system is at least 30 seconds. If the robot doesn't have an Internet connection or has a slow connection, startup will require more time. If the robot wasn't cleanly shutdown, startup will take more time.

```
2025-03-07 10:03:36,251 INFO updater.py version ### started
2025-03-07 10:03:36,260 INFO CPU serial ################
2025-03-07 10:03:36,260 INFO ROS_DOMAIN_ID=##
2025-03-07 10:03:36,335 INFO Configuring log server
2025-03-07 10:03:36,336 INFO Starting log server
2025-03-07 10:03:36,345 INFO Log server running as ####
2025-03-07 10:03:43,013 INFO Checking Internet connectivity
2025-03-07 10:03:44,228 INFO starting RoboQuest
2025-03-07 10:03:44,275 WARNING No rq_core container found
2025-03-07 10:03:44,285 WARNING No rq_ui container found
2025-03-07 10:03:46,479 INFO Container rq_core started
2025-03-07 10:03:48,559 INFO Container rq_ui started
2025-03-07 10:03:51,562 WARNING RuntimeError with event_detected
2025-03-07 10:03:51,563 WARNING  GPIO.getmode(): None
```
