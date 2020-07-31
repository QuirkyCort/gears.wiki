The robot and the image world are highly customizable by editing their [JSON (Javascript Object Notation)](https://en.wikipedia.org/wiki/JSON) configuration files. If you're comfortable with the JSON format, you can edit it using any text editor. Otherwise, the use of a specialized JSON editor such as the [JSON Editor Online](https://jsoneditoronline.org) can help minimize errors.

Unless otherwise stated, all distances are in cm and all angles are in radians.

## Robot Configurations

### Start
* Click **"Robot -> Select Robot"** and choose the robot that is closest to your desired configuration. Click **"Ok"**.
* Click **"Robot -> Save to file"**.
* Open the saved file in your text editor or JSON editor.

### Ignore
You can safely ignore these fields.
* **name, shortDescription, longDescription, longerDescription, thumbnail**

### Body and Wheels
These are the parameters for the main body. They do what their names suggests.
* **bodyHeight, bodyWidth, bodyLength**

These are the wheels parameters.
* These two should be obvious: **wheelDiameter, wheelWidth**
* There's a small gap between the body and the wheel. This parameter controls the size of this gap: **wheelToBodyOffset**
* **bodyEdgeToWheelCenterY**: Distance between center of wheel and the bottom of the body.
* **bodyEdgeToWheelCenterZ**: Distance between the center of wheel and the front of the body.

These controls the physics parameters. The units do not have any significant meaning.
* These controls the simulated mass: **bodyMass, wheelMass**
* These controls the friction coefficient: **wheelFriction, bodyFriction**
* **casterMass** and **casterFriction** has no effects.

### Components
The "components" option specifies the sensors and actuators on this robot. Example:

```
 "components": [
    {
      "type": "ColorSensor",
      "position": [
        0,
        -1,
        9
      ],
      "rotation": [
        1.5707963267948966,
        0,
        0
      ],
      "options": null
    },
    {
      "type": "MagnetActuator",
      "position": [
        0,
        -1,
        3
      ],
      "rotation": [
        0,
        0,
        0
      ],
      "options": null
    }
  ]
```
This example contains two components; a Color sensor and an Electro-magnet. For most of the components in the pre-configured robot, "options" is set to null. This means to use the default configurations. You can read the wiki page for each sensor / actuator to find out what the default configurations is and change them if required.

The 3 numbers under "position" specifies the position of the component relative to the center of the robot body. Using "position": [0, 0, 0] will place the component inside the main body, and is generally not what you want.

The 3 numbers under "rotation" specifies the rotation of the component in radians. The first number is for the left-right axis, the second for the up-down axis, and the third for the forward-back axis. Some components cannot be rotated.

