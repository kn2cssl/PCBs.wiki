Here are some points about the board, for more information please refer to schematics (it's easy to learn them)

## [MPU6050](https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/): Gyro +Gyro + Accelerometer
We didn't use it till now, but a simple code is written in older version of [firmware](https://github.com/kn2cssl/MainBoardCode_v5-blue-board-/tree/Mina%2CSara(Gyro)/main%20code/base1/src). There you find a driver for MPU6050, but it needs some manipulations to be used in ATxmega64a3.

![mpu6050](https://github.com/kn2cssl/PCBs/blob/e438c0919ef8309076848b0f273db1185f704af5/MainPCBV6.2/mpu6050.png)

## Power
> TODO : There is a wrong usage in GND and AGND. GND is a noiseless version of AGND. They are connected to each other with a  [ferrite bead](https://en.wikipedia.org/wiki/Ferrite_bead). We should use AGND for components which use unregulated battery voltage,12 , and use GND for components which use regulated voltage , i.e. 5 volt, 3.3 volt and 1.2 volt.


## Current sensors
> TODO : There is a voltage divider in output of each sensor. All of them should be replaced with the following circuit :

:white_check_mark: **Correct** 

![Correct voltage divider](https://github.com/kn2cssl/PCBs/blob/e438c0919ef8309076848b0f273db1185f704af5/MainPCBV6.2/voltage%20divider-new.png)

:negative_squared_cross_mark: **Wrong**

![Wrong voltage divider](https://github.com/kn2cssl/PCBs/blob/e438c0919ef8309076848b0f273db1185f704af5/MainPCBV6.2/voltage%20divider-old.png)

## LED
It's better to use simpler circuits to eliminate the extra cost and make it easy to debug.

Simple circuit :

![simple](https://github.com/kn2cssl/PCBs/blob/e438c0919ef8309076848b0f273db1185f704af5/MainPCBV6.2/led-new.png) 


What we used in our boards : 

![](https://github.com/kn2cssl/PCBs/blob/e438c0919ef8309076848b0f273db1185f704af5/MainPCBV6.2/led-old.png)