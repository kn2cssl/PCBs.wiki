#What does a kick board do?
It supplies energy for kicking or chipping a ball. In general these kind of circuits charges a set of capacitors to a high voltage and then discharges them to a solenoid which shoots a iron core. This iron core is now has the needed energy to kick chip a ball.
![](https://github.com/kn2cssl/PCBs/blob/a42c06a02587810ae03bb9bf30b9191727257fe8/shoot_v4/kick%20board.bmp)
#Kick circuit parts
:one: charging capacitor

A PWM signal controls a MOSFET which excites currents in a toroid. When MOSFET is **on**, exited current goes to GND. When it is **off **that exited current continues to flowing through toroid, but into capacitor banks not to GND.

* Charging capacitors
 ![](https://github.com/kn2cssl/PCBs/blob/a42c06a02587810ae03bb9bf30b9191727257fe8/shoot_v4/charging.png)

* Capacitor banks
![](https://github.com/kn2cssl/PCBs/blob/a42c06a02587810ae03bb9bf30b9191727257fe8/shoot_v4/banks.png)

:one: discharging capacitor

There is two solenoids, one for kicking and one for chipping. Each one has a MOSFET in series which controls the amount of current flow through the solenoid. With the help of PWM we can controls current flow,and as a result speed of iron core and speed of ball.
![](https://github.com/kn2cssl/PCBs/blob/a42c06a02587810ae03bb9bf30b9191727257fe8/shoot_v4/discharging.png)