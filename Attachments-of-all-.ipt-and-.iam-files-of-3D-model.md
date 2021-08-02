## 8.1 Motor Sizing:

**Knowns:-**

*Acceleration due to gravity(g) = 9.8 m/s^

*Mass to hold = 400g

*Coefficient of friction = 0.9

*FOS = 1.5

## Weight of leg = density * volume
1) Volume = L * B * H = 90 * 25 * 5 mm = 11250 mm^3 = 11.250 cm^3

2) Density of acrylic sheet = 1.185 g/cm^3

3) Mass = 1.185 * 11.25 g = 13.331g = 0.01331 Kg

4) Force = m(in Kg) * g = 0.01331 * 9.8 = 0.13044 N

5) Torque = F * radius = 0.01331 * 0.090 = 0.01174 Nm = 0.1174 Kg-cm

6) Total torque = Torque * FOS = 0.1174 * 1.5 = 0.1761 Kg-cm

By comparing different types of servo motors, we need 9 SG90S Servo Motors.


## 8.2 Power Calculation:

|SL NO.|Components|Quantity|Voltage Required|Current drawn|
|------|----------|--------|----------------|-------------|
|1|Servo motor|9|6V|650mA|
|2|Ultrasonic sensor|1|5V|15mA|
|3|Arduino|1|6V|100mA|
|4|IR Sensor|1|5V|5mA|

For 5v total current = 15+5 = 20 mA
                     

For 6v total current = (650 * 9 )+100= 5950 mA.

Total current = 5950 + 20 = 5970mA

FOS = 1.2

Total current required by bot  = 5970 * 1.2 = 7164 mA 

Required mAh = Total current * No of hours
                 
Number of hours = 2 

Required mAh = 14328 mAh

Therefore, we require around 14328mAh, 9V battery to run our bot.



