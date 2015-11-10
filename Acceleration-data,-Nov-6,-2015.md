## Acceleration with 46 teeth sprocket - Summary
November 9th, 2015, Xander as a driver

Still wet track, using slicks. The time was better than last time (~5.4s instead of ~5.6s), and given it was in wet conditions the time would probably be even better on dry track. We definitely did spin the wheels at the start.

### Torque
First, we changed the settings in the controller to 500Nm max torque. Practically we can see that the motor still tops out at 410Nm which is the value defined in the datasheet. So we know that we can get (at least a briefly) the max torque, as shown below: ![torque](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/xander_accel_torque.png)

Notice the fade-off (blue is the actual torque, green the commanded torque) - most likely it is related to the rising RPM, and we might be able to change the controller settings to command full torque during whole acceleration event. But since the actual torque is significantly lower than the commanded torque anyway, we are probably at the limit of the motor (given our powertrain).

### Speed (RPM)
Top speed is 2359 RPM which is almost identical to our previous runs with the smaller sprocket (2300RPM with 44 teeth sprocket). Not much difference, but definitely measurable.

![speed](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/xander_accel_motor_speed.png)

### Current
Peak current is 255A (in comparison with 248A with the smaller sprocket). Again, that reflects that slight increase in torque. We should size our powertrain accordingly, because it is likely that ~250A for the acceleration run is the peak current we will have.

![current](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/xander_accel_current.png)

### Power
Here it gets interesting. The peak power taken from the battery pack is 49kW (compare with 43kW with smaller sprocket), which is definitely the most power we ever achieved with our motor.

![power](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/xander_accel_power.png)

### Cell temperatures
There is a measurable change in the cell temperatures even after a single acceleration run. The change is of ~1 degree Celsius. Note that the max cell temperature is ~60 degrees Celsius, so definitely not a problem here.

![temps](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/xander_accel_cell_temp.png)

### Cell voltages
We can definitely notice that the cells are not perfectly balanced (and we can balance the more), and that their voltage difference gets larger during the acceleration event - this is kind of hard work for the cells.

![voltages](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/xander_accel_cell_voltages.png)

 