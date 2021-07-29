# 4.5.1 MOTOR SIZING :
* Diameter of the Shaft =1.264inch =**3.21cm**
* Mass of the material on the Motor : 
  1. Density of the Acrylic sheet =**1.185gm/cubic cm**
  2. Acrylic sheet used =22.86 cubic cm, weight =1.185*22.86 =**27gm**
  3. Sticks type 5A, weight =100gm
  4. (3mm bolts)*(4)+(3mm nut)*(2) =(80gm)*(4)+(80gm)*(2) =**480gm**
* **Total mass =607gm**
* Torque =(mass)*(diameter of shaft)/2
* Torque =(0.607)*(3.21)/2=0.975kg-cm
* FOS=1.2
* **(Torque)*(FOS)=(0.975)*(1.2)=1.17kg-cm**
* ###  **SERVO MODEL: sg 90 TOWER pro**


***

# 4.5.2 BATTERY SIZING :  
  ## a)For one Battery unit : 

|Sl. No|Electronic material|Current required|Voltage|Quantity|Total consumption|
|------|-------------------|----------------|-------|--------|-----------------|
|01|sg 90 TOWER Pro|650mA|5V|01|650mA|
|02|LED |25mA|4.5V|03|75mA|
|03|IR sensor|8mA|5V|01|8mA|
|04|Buzzer|10mA|5V|01|10mA|
|05|Arduino UNO|80mA|5V|01|80mA|

Here Factor of safety for Battery is 1.5
* Total consumption = FOS*823mA
                    =(1.5)*823mA
                    =1.235A
* Required battery voltage = 5V
* Power requirement = 5V 1.250A

## b)Battery for remote : 

|Sl. No.|Battery|Capacity|Voltage|Quantity|
|-------|-------|--------|-------|--------|
|01|Coin battery|225mAh|3V|01|

### Specifications of the Batteries used :  
|Sl.No.|Battery used|Quantity|Capacity|Voltage|
|------|------------|--------|--------|-------|
|01|Orange 18650 Li-ion|01|2000mAh|5V| 
|02|Panasonic CR 2032|01|225mAh|3V|