This simulates a color sensor, not unlike those found on a Lego EV3 robot.

## Working Principles (Simulator)

It works by simulating a virtual camera at the sensor location, capturing an image, then processing the image pixels to determine the average RGB values. This approach allows the sensor to detect colors and textures on any object in the simulator, even if there are multiple objects in the field of view simultaneously. When capturing the image for the color sensor, all lightings are temporarily disabled, so the result is not affected by shadows or angle of lighting.

## Differences from a real sensor

* Readings from a real sensor is affected by distance (ie. nearer objects gives a higher value). The simulated sensor readings is not affected by distance, as long as the object is within range (...currently 5cm). This range is set to 5cm by default.

* When in reflected light intensity mode, an EV3 color sensor uses only the red channel. The simulated sensor uses the average of red, green, and blue.

* The Lego EV3 is capable of making thousands of color sensor readings per second. As the process of rendering an image for the virtual camera is slow, the number of readings per second for the simulated sensor is much lower. Depending on the CPU and graphics card, you may see as little as 20 - 30 readings per second.

## Configurations
Default values are shown below.
```
type: 'ColorSensor',
options: {
  sensorResolution: 8,
  sensorMinRange: 0.1,
  sensorMaxRange: 5,
  sensorFov: 1.3
}
```