# ECE484 Midterm Project: Water Depth and Flow Sensors
by Aaron Benjamin

## Project Demo Videos
Depth Sensor Demo: [https://youtube.com/shorts/YZIWCTGPTbU?feature=share](https://youtube.com/shorts/YZIWCTGPTbU?feature=share)

Flow Sensor Demo: [https://youtube.com/shorts/4wASz75VndM?feature=share](https://youtube.com/shorts/4wASz75VndM?feature=share)

## Flow Sensor Info
Contains project code for interfacing with the DIGITEN FL-S401A Sensor.

![](https://m.media-amazon.com/images/I/41Jxh7DVbRL._SY445_SX342_QL70_FMwebp_.jpg)

Signal pin is connected to digital pin 2.

Calculates frequency utilizing INT0_vect interrupt. 

LEDs on pins 9, 10, and 11 indicate speed of water flow.

pin 9 - Green LED for high flow rates. (0.3 < q < 3)

pin 10 - Yellow LED for medium flow rates. (3 < q < 5)

pin 11 - Red LED for low flow rates. (5 < q)


Sensor sends square wave signal with frequency proportional to water flow rate.

Rate is calculated from signal frequency by: F = 98*Q(L/min)

Updates value every second.

## Depth Sensor Info
Project code for interfacing with water depth sensor: 

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.shopify.com%2Fs%2Ffiles%2F1%2F0012%2F8063%2F9031%2Fproducts%2FODSeven_5_10a9b79f-a05b-4619-962d-9b495f4875fd_x700.jpg%3Fv%3D1556170055&f=1&nofb=1&ipt=ebb52b3ae539e84c528270f2c24fe07ede49d758c3c13a86c876006bc2826e47&ipo=images)

Reads value from A0 pin.

Activates LEDs based on water level.

Updates value every 0.1 seconds.