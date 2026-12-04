## Feature tour

![TestBrailleRAP main screen](./img/screen_all.png)

### Connect / Disconnect
Before using the software features, you need to establish the serial communication with the device. Select the **communication port** in the select box, and use the **Connect** button to communicate with the BrailleRAP.

If you don't see the communication port with the BrailleRAP, maybe you have plugged the USB cable after starting the software. You can use the **Refresh** button to refresh the communication port list.


![The com port selection and connection/deconnection buttons](./img/connect.png)



### Limit switch
 On the top left, the button **Endstop status** refresh the state of the 2 limit switches and display limit switch state just beside the **Endstop status** button.

![The endstop button](./img/endstop.png)

Endstop X axis

| Status  | meaning                                                               |
|---------|-----------------------------------------------------------------------|
| **????**    | unknown, you need to refresh the state with **Endstop status** button |
| **On**      | The bottom carriage hit the limit switch on the right                 |
| **Off**     | The bottom carriage do not hit the bottom carriage                    |

Endstop Y axis (paper)

| Status  | meaning                                                               |
|---------|-----------------------------------------------------------------------|
| **????**    | unknown, you need to refresh the state with **Endstop status** button |
| **On**      | A sheet of paper is present in the embosser                           |
| **Off**     | There is no sheet of paper under the limit switch                     |


### Homing

 Homing an axis is the action where the device use the motor of an axis to move and gently activate / deactivate the limit switch to set the 0 of the axis. You can home X and Y one axis at a time, or the 2 axis. Please note that the device has no idea of the carriage position before a homing course.

 ![The homing interface with 3 buttons](./img/homing.png)

 | Button  | Action                                                               |
 |---------|-----------------------------------------------------------------------|
 | **Home X**    | Start a homing course on the **X** axis. Embossing head will move toward the endswitch, gently bump on it the stop |
 | **Home Y**      | If paper is not loaded the device will load the paper and run a homing course. If paper is loaded, the device unload it until it can gently bump on the top edge of the sheet |                           |
 | **Home XY**  | Home the **X** axis, then the **Y** axis |                     |


### Moving embossing head
 You can use the interface to interact with the device's motors. X Motor will move the embossing head from the left to the right. Y motor will move the paper sheet forward or backward.

 ![The buttons to move embossing head or paper sheet](./img/moveaxis.png)

 | **Buttons** | **Action**                                                              |
 |-------------|-------------------------------------------------------------------------|
 | **X--**     | Move the embossing head 10 mm toward left side                          |
 | **X-**      | Move the embossing head 1 mm toward left side                           |
 | **X+**      | Move the embossing head 1 mm toward right side                          |
 | **X++**     | Move the embossing head 10 mm toward right side                         |

```{note}
Please note that BrailleRAP not allow you to move outside the print area, you may need to achieve a homing course to set the 0 position of each axis before using any move button. 
```

### Make a dot
 You can use the **Make a dot** button to activate the solenoid and pinch the paper between the bottom Braille stylus and the top anvil. This will emboss a single dot on the paper sheet at the embossing head position.

 ![The make a dot button](./img/makedot.png)

### Speed and Acceleration
 You can use the speed and acceleration select boxes to change the BrailleRAP movement speed and acceleration.

 ![Select boxes to change speed and acceleration](./img/speed-accel.png)

 ```{note}
 Speed and Acceleration parameters apply to all head or paper move, with the move command button, or with the test files.
 ```

 ### Test files
 **TestBrailleRAP** host a few example file to quickly emboss an example or a validation file to test the BrailleRAP device and the Braille quality.

 ![Test files selection and sending](./img/testfiles.png)



