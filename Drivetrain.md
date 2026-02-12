# What is Drivetrain?
* Allows the robot to move, rotate by degrees/to a heading, and respond to changes in its rotational orientation, depending on how it is coded
* It can be more precise with additions to the robot, such as an inertial sensor, GPS sensor, or gyro sensor
* Think of it as a game. Your drivetrain is like your WASD controls, but for a robot

# Drivetrain Methods/Functions

## Actions(Move the robot)

### drive
* Drives forwards or reverse depending on the arguments put into the parameters

* **SYNTAX**:
drivetrain.drive(direction, velocity, units)

**PARAMETERS**
1. direction: Direction the robot drives
 > Two syntax: FOWARD, REVERSE
2. velocity: Optional, default is 50%
3. units: If you do change velo, you need to use units
> Three syntax: RPM(default), PERCENT, VelocityUnits.DPS(degrees per second)

Examples:

* Drive backwards, then stop

drivetrain.drive(REVERSE)

wait(4, MINUTES)

drivetrain.stop()


* Using velocity and units, 400 degrees per second

drivetrain.drive(FORWARD, 400.0, VelocityUnits.DPS)


### drive_for

* Moves the robot a specified distance using the current velocity.

* **SYNTAX:** drivetrain.drive_for(direction, distance, units, velocity, units_v, wait)

**PARAMETERS**

1. direction: Direction the robot drives
> Two syntax: FORWARDS, REVERSE
2. distance: Distance the robot drives
> Syntax: A float value of the distance being traveled
3. units: Units for distance
> Two syntax: INCHES(default), MM
4. velocity: Depending on the unit, the speed of the robot
> Syntax: A float or integer value, default is 50%
5. units_v: Unit representing the velocity:
> Three syntax: RPM(default), PERCENT, VelocityUnits.DPS(degrees per second)
6. wait: Waits until drive_for is completed before executing next commands
> Two syntax: wait=True(default), wait=False

