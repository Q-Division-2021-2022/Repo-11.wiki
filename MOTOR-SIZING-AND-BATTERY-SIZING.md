|SL.NO| Components| QTY| Operating Voltage| Maximum current|
|-----|-----------|----|------------------|----------------|
|1|DC Motor|1|12V|600mA|
|2|Ardunio Mega 2560|1|5V|100mA|
|3|Servo Motor(SG90)|2|5V|1400mA|
|4|RGB Sensor|1|5.5V|3mA|

## MOTOR SIZING
### Total mass calculation 
Foam density=1g/cubic cm

Acrylic Sheet Density=1.859/cubic cm

Volume of container=3500cubic cm

Mass=3500*1.185*1=4147.5

Total mass=4.14kg

### Force calculation

F=mg=4.14*9.8=40.572N

### Torque calculation
Torque=F*D

      =40.57*0.009m

      =0.1825Nm

T=0.1825*100*0.098

 =1.788kgcm

## Battery sizing 

Maximum current drawn by DC motor =1400mA

No of DC Motor=1

NO of Hours=4h

I=600*4*1

 =2400mAH

 =2.4Ahr

### Power supply calculation

FOS=1.5

After multiplying FOS we get

12~0.6*1.5=0.9A

5V~1.5*1.5=2.25A

We require it for 4hrs capacitor which we require will be
 
12V~7.8AH

5V~7.15AH