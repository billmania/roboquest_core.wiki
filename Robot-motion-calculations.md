# Robot motion calculations
## Units

* robot travels forward on the positive X axis
* positive Y axis is to the robot's left, in the horizontal plane
* positive Z axis is up, from the XY plane
* linear velocity LV in signed meters per second
* angular velocity AV in signed radians per second, positive turns are about the Z axis, from the positive X toward the positive Y

## Constants
* RPM_TO_TPS = 1.25
* SR - radius of the drive sprocket in meters
* TL - length of the drive track in meters
* TS - distance between the centers of the two tracks in meters

## Linear velocity

1. 2 * PI * SR = sprocket circumference in meters scm
2. LV * 60 = meters per minute mM
3. mM / TL = track revolutions per minute trM
4. trM / scm = sprocket revolutions per minute sRPM
5. sRPM * 1.25 = drive motor encoder ticks per second

## Angular velocity

1. 