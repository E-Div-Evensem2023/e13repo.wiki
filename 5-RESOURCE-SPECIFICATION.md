## List of components:
|SL No.| Quantity |Name| Image |
|------------|---------|--------|----------------|
|  1| 1| Arduino|![image](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/5d2b13dd-17e4-418e-82f2-7c8827ce2073)|
|2|1|DC Motor|![image](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/08d1ed36-9dfb-414c-b24f-3d290aa73037)|
|3|1|Conveyor belt|![Screenshot 2023-07-02 151229](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/44499720-4563-44b9-9978-d3e3f5d289cf)|
|4|1|IR sensor|![image](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/da4408a4-530a-46f9-aff5-a2dc53ba293b)|
|5|1|Linkages|![5636bc76-4fe9-40d9-abfe-d4c25db3628e](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/dcf73587-f76c-410a-8552-b58ce766c87b)|

## Motor And Adapter Selection:

Assumption:

Conveyor belt mass = 50g = 0.05kg

Density of PVC = 1.38g/cm^3

Cylindrical Shaft:

radius = 3cm

height = 8cm

volume = pi * r^2 * h
       
      =3.14*9*8

      =226.08cm^3

mass = volume * density of PVC

     =226.08*1.38g/cm^3

     =312g

     =0.312kg

one milk packet weight = 20g


4 milk packets weight = 4 * 20 
                      = 80g
                       = 0.08kg

Total mass = Mass of belt + Mass of shafts + Mass of milk packets

           = 0.05kg + 0.312kg + 0.08kg

           = 0.442kg

Force = Coefficient of friction * Total mass

      = 0.3 * 0.442kg

      = 0.132 N

Torque = Force * distance

       = F * r * 1.5   [FOS = 1.5]

       = 0.132 * 0.03 * 1.5

       = 0.00594 N-m
       = 5.94 * 10^-3 N-m

       =5.94 * 10^-3/0.0981

       =60.55 * 10^-3 kg-cm


## Power Calculations:

|5V|Quantity|Current|Total Current|
|--|--------|-------|-------------|
|Arduino mega 2560|1|400mA|400*1.5=600mA=0.6A|
|IR Sensor|1|20mA|20*1.5=30mA=0.03A|

Total Current = 0.6 +0.03 = 0.63A

P = V * I

  = 5 * 0.63

  = 3.15 W.

|12V|Quantity|Current|Total Current|
|---|--------|-------|-------------|
|DC Motor|1|300mA|300*1.5=450mA=0.45A|

P = V * I

  = 12 * 0.45

  =5.4 W.

We decided to use DC Motor of 10rpm.

We decided to use 12V 2A adapter for DC Motor, and 5V 1A adapter for arduino and IR sensor.

