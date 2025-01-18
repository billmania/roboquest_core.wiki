# Robot motion calculations
## Units

* robot travels forward on the positive X axis
* positive Y axis is to the robot's left, in the horizontal plane
* positive Z axis is up, from the XY plane
* linear velocity LV in signed meters per second
* angular velocity AV in signed radians per second, positive turns are about the Z axis, from the positive X toward the positive Y, both forward and reverse

## Constants
* RT = 1.25 - convert a motor output RPM to ticks per second
* SR - radius of the drive sprocket in meters
* TL - length of the drive track in meters
* TS - distance between the centers of the two tracks in meters
* LRPM - RPM for the left motor
* RRPM - RPM for the right motor

## Linear velocity

1. 2 * PI * SR = sprocket circumference in meters scm
2. LV * 60 = meters per minute mM
3. mM / TL = track revolutions per minute trM
4. trM / scm = linear velocity sprocket revolutions per minute lsRPM

LV * 60 / TL / scm = lsRPM

## Angular velocity

1. 2 * PI * SR = sprocket circumference in meters scm
2. TS / 2 = angular radius AR
3. AV * 60 = radians per minute rM
4. rM * (TS / 2) = angular velocity in meters per minute amM
5. amM / TL = track revolutions per minute trM (ignoring slip)
6. trM / scm = angular velocity sprocket revolutions per minute asRPM

AV * 60 * AR / TL / scm = asRPM

## Combined motor command

1. LRPM = lsRPM - asRPM
2. RRPM = lsRPM + asRPM
3. LTPS = LRPM * RT
4. RTPS = RRPM * RT