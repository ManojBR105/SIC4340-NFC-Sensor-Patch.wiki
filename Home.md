# SIC4340 Development Board

Silicon craft's official product [page](https://www.sic.co.th/product/sic4340/#).

![Development Board](https://user-images.githubusercontent.com/26399255/137038939-940220b3-7695-4590-8b42-fa9a89dfe89b.png)

## PCB Antenna properties

The PCB Antenna on the development board is Rectangular Spiral Antenna with the following properties.

| Name        | Value       |
| ----------- | ----------- |
| Coil Width  | 43.00 mm    |
| Coil Length | 27.85 mm    |
| No. of Turns| 5           |
| Trace Width | 0.381 mm    |
| Clearance   | 0.254 mm    |
| Inductance  | 1.98 uH     |
| Resistance  | 1.1 Ω       |

### Performance

The range performance of the development board was tested with a smartphone (Asus Zenfone 5Z). The results might vary for different devices.

***dx, dy and dz*** are displacements in the x-axis(width), y-axis(length), z-axis(height) from the center of the coil to the center of NFC antenna inside the smartphone.

***RL*** is the load resistance connected acros **Vdd** and **Gnd**.

***VL and IL*** are the voltage across and current through the load resistor.

***PL*** is the power delivered to the load resistor.


|dx in mm|dy in mm|dz in mm|RL in KΩ|VL in volts|PL in mW|IL in mA|
|--------|--------|--------|--------|-----------|--------|--------|
|0	 |0	  |0	   |0.55    |	4.69	|39.99   | 8.52   |
|						                  |
|10	 |0	  |0       |0.924   |	3.19	|11.01   | 3.45   |
|20	 |0	  |0	   |1.111   |	2.96	|7.88    | 2.66   |
|30	 |0	  |0	   |1.328   |	2.84	|6.07    | 2.13   |
|                                                                 |						
|0	 |10	  |0	   |0.591   |	4.62	|36.11   | 7.81   |
|0	 |20	  |0	   |0.785   |	3.49	|15.51   | 4.44   |
|0	 |26	  |0	   |1.478   |	2.79	|5.26    | 1.88   |
|						                  |
|0	 |0	  |10	   |0.977   |	3.23	|10.67	 |3.30    |
|0	 |0	  |17	   |1.317   |   3.03	|6.97	 |2.30    |
|0	 |0	  |27	   |3.2	    |   2.5	|1.95	 |0.78    |

  
# SIC4340 Chip Details

## SIC4340 Architecture

![Architecture](https://user-images.githubusercontent.com/26399255/137047370-3f050515-c6ce-402e-a309-8f110795e419.png)

The SIC4340 chip has 3 analog sensors connected to ADC and current biasing DAC. The biasing current is programmable and allows for biasing sensors, which enables easy measurement of parameters like resistance.

## Register Map

![Register Map](https://user-images.githubusercontent.com/26399255/137048002-03f1c211-12de-46b0-bed3-40495c889466.png)

The SIC4340 has various registers for configuring parameters of ADC and current DAC. The important registers and their functions are listed below.

### ADC Divider(D) : 

ADC divider is an 8-bit number represented by the letter D in the formula to compute ADC frequency. The range of ADC Divider is 0-255.

### ADC Prescaler(P): 

ADC Prescaler is a 3-bit number represented by the letter P in the formula to compute ADC frequency. The range of ADC Prescaler is 0-7.

The formula to compute ADC Frequency is ***f<sub>adc</sub> = f<sub>c</sub> / [2<sup>P</sup>(D+128)]***. The *f<sub>c</sub>* is typically 13.56Mhz.
