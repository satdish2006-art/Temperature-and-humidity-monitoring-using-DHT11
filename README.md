
# Temperature-and-humidity-monitoring-using-DHT11
## Aim 
To interface a DHT11 sensor with Arduino/ESP32 and display temperature and humidity values. 
Learning Objectives 
•	Understand sensor data acquisition. 
•	Read temperature and relative humidity. 
•	Apply a threshold for high-temperature indication. 
Required Components / Software 
•	Arduino Uno or ESP32 
•	DHT11 module 
•	10kOhm pull-up if required by bare sensor 
•	LED 
•	Buzzer (optional) 
•	Breadboard 
Theory 
DHT11 is a digital temperature/humidity sensor that sends measured values through a digital communication sequence. It is convenient for teaching data acquisition but is comparatively slow and should not be polled excessively. The same experiment can be extended to DHT22 for a wider measurement range. 
 
 
 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
VCC 	DHT11 VCC -> 3.3 V or 5 V according to module/sensor specification 	Power 
DATA 	DHT11 DATA -> Arduino D7 / ESP32 
GPIO 18 	Digital signal 
GND 	DHT11 GND -> GND 	Common reference 
Alarm LED 	D8 -> resistor -> LED -> GND 	High-temp indication 
Procedure 
1)	Install the DHT sensor library supported by the lab environment. 
2)	Wire the DHT11 and LED. 
3)	Upload the program. 
4)	Open Serial Monitor at 115200 baud. 
5)	Verify stable readings. 
6)	Change the temperature threshold and observe the alarm output. 
Program / Logic 



<img width="936" height="767" alt="734885157-40929eb1-6c67-42f9-92bb-760e2d24aa57" src="https://github.com/user-attachments/assets/285f0ef3-bf98-4ecf-8e5c-5c17dce1e9f0" />



Result 
The DHT11 values are acquired successfully and the threshold alarm responds correctly. 
Result 
The DHT11 values are acquired successfully and the threshold alarm responds correctly. 
