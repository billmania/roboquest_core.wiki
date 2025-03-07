# Theory of Operation - Shutdown

Requires updater.py v18.

There are three ways to perform a clean shutdown of the robot.

The first is to depress and hold the small power button on the back side of the robot. The second is to use the shutdown button in the configuration settings of the browser UI. Lastly, the reboot button in the configuration settings causes a clean shutdown, followed immediately by an automatic startup.

If the robot's battery is depleted, or the large power rocker switch is opened, or if the battery is disconnected, while the robot is powered, that will prevent a clean shutdown.

## Using the browser UI shutdown button in the configuration setting will cause these entries in the log file:

```
2025-03-07 10:19:59,366 INFO SHUTDOWN command with args: <UI>
2025-03-07 10:19:59,367 WARNING HAT UI not available for: SHUTDOWN
2025-03-07 10:19:59,367 WARNING Shutdown triggered by UI
2025-03-07 10:19:59,505 INFO Shutdown signal: 15
2025-03-07 10:19:59,508 INFO Shutdown signal: 15
2025-03-07 10:19:59,577 INFO Stopping containers
2025-03-07 10:19:59,578 INFO Stopping containers
```

## Using the browser UI reboot button in the configuration setting:

```
2025-03-07 10:35:05,490 INFO REBOOT command with args: <UI>
2025-03-07 10:35:05,491 WARNING HAT UI not available for: REBOOT
2025-03-07 10:35:05,491 INFO Reboot triggered by REBOOT
2025-03-07 10:35:05,492 INFO Stopping containers
2025-03-07 10:35:05,750 INFO Stopped rq_core
2025-03-07 10:35:05,902 INFO Stopped rq_ui
2025-03-07 10:35:05,903 INFO Containers stopped
```

## Using the robot's power button on the back:

```
2025-03-07 10:31:42,430 WARNING Shutdown by BUTTON
2025-03-07 10:31:42,613 INFO Shutdown signal: 15
2025-03-07 10:31:42,617 INFO Shutdown signal: 15
2025-03-07 10:31:42,618 INFO Stopping containers
2025-03-07 10:31:42,615 INFO Stopping containers
```