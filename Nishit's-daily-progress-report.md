## Day 1 (22nd May 2018)

1. nRF24L01 is a single chip radio transceiver for the world wide 2.4 - 2.5 GHz ISM band. 
2. power consumption:- 
 * vtg range 1.8 to 3.6v
 * current rating:-10.5mA normal,32 uA stand by mode,900 nA power down mode,13 mA transmit,18 mA recive  
 * Interface via SPI protocol
 * power consumption is low as compare to other wireless module
 * Shockburst mode low power consumption
 * Datasheet ([refer](https://www.sparkfun.com/datasheets/Components/nRF24L01_prelim_prod_spec_1_2.pdf))
 
---
## Day 2 (23rd May 2018)

* #### Study of LDO datasheets
  - AMS117 ([refer](http://pdf1.alldatasheet.com/datasheet-pdf/view/49118/ADMOS/AMS1117.html))
    - cost:- Rs. 12
  - LM1117 ([refer](http://www.ti.com/lit/ds/symlink/lm1117.pdf))
    - cost:- Rs. 5
  - AP2112 ([refer](http://pdf1.alldatasheet.com/datasheet-pdf/view/453659/BCDSEMI/AP2112.html))
    - cost:- Rs. 5.75  

---
## Day 3 (24th May 2018)

* #### Hardware interface with arduino pro mini & nRF2401
* #### Measure current of arduino pro mini supply through FTDI chip
  - Sleep mode :- 3.23mA
  - Normal mode :- 11.5mA

---
## Day 4 (25th May 2018)

* #### Design circuit in eagle schematic and done routing (Arduino pro mini & nRF24l01)
* #### Made hardware of that design and test it
* #### Measure sleep mode current of arduino on hardware (Supply through a battery)
  - when nRF24l01 is connected :- 2.01mA
  - When nRF24l01 is not connected :- 0.6mA
* #### Rang test in indoor environment 
---
## Day 5 (26th May 2018)

* #### Study of boost convertor IC
  - tps61081([REFER](http://pdf1.alldatasheet.com/datasheet-pdf/view/180886/TI/TPS61081.html))
  - fp6291([REFER](http://www.feeling-tech.com.tw/km-master/ezcatfiles/cust/img/img/24/fp6291v070.pdf))
* #### Rang test in outdoor environment (terrace farm)

---