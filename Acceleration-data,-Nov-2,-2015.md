## Acceleration with 44 teeth sprocket - Summary
Josiah's acceleration run, November 2nd, 2015

Time: ~5 seconds, so very slow in comparison with other cars. Track length as in the competition. Dry conditions, no wheel slip. 44 teeth sprocket.

Some findings:

### Acceleration
The measured acceleration was at -14m/s^2 peak, but the sensors are noisy and the update rate slow. So take this picture just as a reference.![accel nate](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_nate.png)


***

### Temperatures
Temperature of the power boards in RMS rises noticeably during one heat, but nothing we should worry about.
![RMS_temp](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_josiah_controller_temps.png)

Temperature of the motor and rest of the power train however doesn't change at all.
![powertrain temperatures](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_josiah_powertrain_temps.png)

***

### Torque
The commanded and the estimated motor torques went as high as 400Nm.
![motor torque](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_josiah_torque.png)

Oddly that is more than we should be allowed - Remy motor according to the datasheet can do only ~320Nm peak.
![REMY torque curve](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/remy_power_curve.png)

***

### Speed
Top speed (RPM) of the motor was 2300 RPM, the max.allowed RPM is 3000. At 2300 RPM our speed is ~43mph (so that was our top speed), at 3000 RPM the top speed is ~56mph.
![remy rpm](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_josiah_rpm.png)

***

### Current
The peak current was 250A(!) which is rather large but probably OK given the size of our fuse. Definitely more than we expected. But still easy for the batteries, they can give twice as much (480A for 10s)
![accel current](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_josiah_current.png)


***


### Power
Most importantly, if we count in the powertrain inefficiency (up to the motor), the peak power that batteries were giving to the RMS was 42kW. That is still perfectly within what Emraxx  228 is capable of.
![accel power](https://github.com/VikingMotorsports/VikingMotorsports.github.io/blob/master/pictures/accel_josiah_power.png)