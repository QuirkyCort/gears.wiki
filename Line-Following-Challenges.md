# Line Following Challenges

This set of challenges involves programming your robot to follow a line using the color sensor. Later challenges adds in obstacles to avoid and junctions to navigate.

An additional meta-challenge to attempt, would be to write a single program that can complete all of the challenges (except "Junctions 1"). This means that you can only press "Run" at the start of each challenge, without making any changes to your program.

## Simple Curves & Sharp Turns

These challenges covers the basics of line following. You can complete them using either a single color sensor or a double color sensor robot, but a single sensor robot is recommended if this is your first time doing line following.

Some materials you can refer to for line following http://www.aposteriori.com.sg/wp-content/uploads/2019/07/Single-Line-Follower.pdf Note that while the notes uses a reflected light intensity range of 0 to 100 (...typical for the EV3-G software), Gears uses the range 0 to 255, so you'll need to adjust accordingly. When using a real robot, you must conduct tests to determine the range (...or perform calibration if available) as it will depend on the sensor as well as the surface being measured.

## Gaps 1 & 2

To cross a gap while line following, you'll need to use a robot with two color sensors, one on each side of the line. You'll need to use the **difference** between the left and right sensor to control your turn. Beyond that, it works largely the same as a single sensor line follower.

The actual crossing of the gap requires no special handling, but getting the robot to straighten out sufficiently before leaving the line can be challenging especially when the straight segment is short and the gap is large (...try "Gaps 2"). You may need to apply some tricks to cross all the gaps in "Gaps 2"...

## Obstacles 1

Here we start with some simple obstacle avoidance. The simplest approach is to use your ultrasonic sensor to detect the obstacle, then just drive around it with a fixed sequence of turns and move. This isn't all that reliable, especially if your robot is moving fast. If you have already done the Gyro challenges, you can use that to improve your obstacle avoidance program, but that isn't the only way. Think about what else you can do!

## Obstacles 2 & 3

Sometimes, one side of the obstacle is blocked (eg. by a wall). These two challenges requires you to detect these obstructions and go by the other way. Depending on where you detect the obstacle (eg. on the first turn or after the second turn), you may need to backtrack more or less. One way to handle this is to use a variable to keep track of how many turns you have made before detecting the obstacle, but there are other ways too...

The obstructed side is randomize on reset.

## Obstacles 4

In the previous obstacles challenges, the obstacle is always the same size and the line always exits on the opposite side. Not so for this challenge.

To handle obstacles of differing size, you'll need some way of detecting the obstacle size. One way is to use a side facing ultrasonic sensor and move until you are passed the obstacle. A GearsBot can have a near unlimited number of sensors, but a real robot will face limitations there. Try thinking about other ways which doesn't require the use of many sensors.

Detecting if you have rejoined the line pass the obstacle can be easily handled using the color sensor.

## Junctions 1

