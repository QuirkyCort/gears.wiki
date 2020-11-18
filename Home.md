# ![](images/logo.png) Welcome to the Gears wiki!

Gears (aka GearsBot) is a 3D Robotics simulator. It supports programming in blocks (...using Blockly), auto-conversion of blocks into Python code, and direct programming in Python (...Ev3dev and Pybricks). The generated Python code can run on both Gears as well as on a real robot with little or no modifications.

Gears is easy enough to be used by beginners, but the primary audience is intermediate to advanced users. Some robotics simulator (eg. Vexcode VR and Ev3DevSim) simplifies the physics simulation to make it easier for beginners, but Gears tries to achieve as realistic a simulation as is practicable. This means that just like a real robot, a GearsBot will experience tire slippages and other effects that prevent the robot from travelling straight without the help of a line or gyro. This can make Gears a little harder to use for beginners, but facilitates intermediate to advanced students in learning how to deal with such inaccuracies in their real robots.

If you'll like to help with documentations, testing, or coding, drop me a message (cort@aposteriori.com.sg). All help are appreciated.

## Sensors and Actuators ([link](https://github.com/QuirkyCort/gears/wiki/Sensors-and-Actuators))

This section describes the sensors and actuators available in Gears. Most of the components are based on EV3 parts, but there are also a few virtual components that only exists in the simulator.

## Challenges ([link](https://github.com/QuirkyCort/gears/wiki/Challenges))

This section describes the challenges available under the "World" button in the Simulator panel.

## Python References

[Ev3dev](https://github.com/QuirkyCort/gears/wiki/Ev3dev-API-Support) Most, but not all API are supported. If something you need is missing, drop me an email or post a new issue on Github.

[Pybricks](https://docs.pybricks.com/en/latest/) Gears currently only generate Pybricks code, but cannot run it. As the official Pybricks API lacks many features used in Gears (eg. no move_tank or move_steering), Gears will add functions to the generate Python to replace them. This can result in messier code.

## Customization Guide ([link](https://github.com/QuirkyCort/gears/wiki/Customization-Guide))

The robot and image world are highly customizable through editing of their downloaded configuration files. This can be useful in creating your own missions and challenges. Read the customization guide to learn how.

## Video Tutorials

[Ultrasonic Sensor tutorial contributed by Kit Mun](https://youtu.be/BIVv3m1G72M)

[Basic Line-Following tutorials by Yoni](https://www.youtube.com/playlist?list=PLVneCsvkxxleq0lx_EgQvLfauwp6CjOiN)

[Line Following Tutorial contributed by Maya (Wings of Dawn Robotics Club)](https://youtu.be/gUrIye0XJ3E)

## FAQ ([link](https://github.com/QuirkyCort/gears/wiki/FAQ))
