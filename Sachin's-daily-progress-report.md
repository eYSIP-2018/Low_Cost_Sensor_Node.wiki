## Day 1 (22nd May 2018)

* #### What is a Unique Selling Proposition (USP)?
  The **unique selling proposition**, or **unique selling point (USP)**, is a marketing concept that refers to any factor or aspect of an object or service that differentiates it from competition and highlights its unique benefits to consumers. A USP answers the question “how is your product better than that of your competitors?”
* #### Researched about different WSN available in comparison with their cost, range, power
  - **Xbee pro:**  
    **Cost:** Rs. 3250  
    **Power:** 60mW to 100mW
  - **Disrubited mesh network module DRF1110N20-N** ([refer](link))  
    **Freq. of operation:** 433 MHz Transceiver  
    **Supply:** 2.1 V - 3.6 V  
    **Range:** 400 to 500 meters
  - **Wireless transcevier CC2420 Namimote with Customization**

* **Overview of WSN** ([refer](https://edisciplinas.usp.br/pluginfile.php/1140742/mod_resource/content/1/Wireless%20Sensor%20Networks.pdf))
* **Datsheet of NRF2401** ([refer](https://www.sparkfun.com/datasheets/RF/nRF2401rev1_1.pdf))
  
  **Specifications**

  - supply range 1.9V - 3.6 V
  - supply current in transmit mode - 10.5 mA
  - supply current in Reciever mode - 18 mA
  - supply current in power down  mode - 400nA
  - three wire serial interface 
  - power dissipiation-90mW
  -  CRC available in hardware 
  - GFSK modulation
  - Diffrent modes of operation 

---
## Day 2 (23rd May 2018)

* #### Study of RF24 library and useful API.  ([refer](http://tmrh20.github.io/RF24/))
* #### power levels in nRF24l01
   - -18 dBm (MIN) ,-12dBm(LOW),-6dBm (HIGH),0dBm(MAX)
* #### Set and get power levels in nRF24l01 
   - using SetPaLelevl(); and GetPalevel();  functions
---
## Day 3 (24th May 2018)

* #### Study Of Low power modes in Atmega328p from Datasheet 
* #### Writing  embedded code for LPM in Power down (*sleep*) mode .
* #### Some new useful API's from RF24 library .
---
## Day 4 (25th May 2018)
*  #### Testing of Power down mode of atmega328p pro mini powering from USB cable through FTDI chip .
*  **Readings on pro mini 3.3V**
   - sleep mode current (3.2mA) all pins set as o/p pins (power led on and LDO in the path of VCC)
* #### testing with battery and AMS117 (3.3v) bypassing the LDO on pro-mini green power led on 
   - sleep mode current 
     * NRF connected on PCB 2.03 mA in sleep mode 
     * NRF removed from PCB
     1. 1.28 mA (1168uA) without making all pin o/p
     2. 0.60 mA (474uA) making all pin as o/p pins 
* #### verification of LPM sleep mode result using Lowpower.h library 
   - matched all the result  with embedded code .
* #### Range test of nRF24l01 in outdoor environment on terres green house farm on different power levels of transmitter.
---
## Day 5 (26th May 2018)

* #### Range test of nRF24l01 in outdoor environment on terres  in green house farm on different power levels of transmitter.
   - reading packet loss after 6 meter in *MIN* Level
   - packet loss after 8 meter in *LOW* level
* ####  Study about packet asssembly in NRF24L01
* ####  Power Consideration In WSN .
* ####  Studied diffrent modes of NRF24L01+ ([refer](https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf))
* #### Studied about channel width and bandwidth of available wireles modules and NRF24L01 .
   - 0 - 124  *(2.4000GHz - 2.5240GHz)* channels available in NRF24L01 .
* ####  *RSSI* study and  Inverse square low of power and distance. *FRISS Equation* Brief study.

---
## Day 6 (28th May 2018)

* #### Range test of nRF24l01 in outdoor environment on terres  in green house farm on different power levels of transmitter.
* ####  Study about Bootloader.
* #### how to burn ARDUINO as ISP bootloader on atmega chip.([refer](http://www.instructables.com/id/How-to-Burn-the-Arduino-BootLoader-on-to-a-AtMega3/))
* #### Burning bootloader on 32TQFP 3.3v chip using arduino pro mini  and related problems ([refer](https://forum.arduino.cc/index.php?topic=80126.0))
---
## Day 7 (29th May 2018)
* #### Range test of nRF24l01 in green house.
  - *MIN* power 6 meter
  - *LOW* power 8 meter 
  - *MAX* power 16 meter
* #### how to install  BOOTLOADER tutorials. ([refer](https://learn.sparkfun.com/tutorials/installing-an-arduino-bootloader))
* #### Different available NRF24L01+ modules such as NRF24L01+PA+LNA.
* #### Difference between NRF24L01 , NRF24L01+,NRF24L01+PA+LNA with reference to performance parameter such as
    - cost, power levels, range ,LNA availability, Receive Power Detector (RPD) parameter.
* #### Study and verification testing of different modes with reference to current consumption in NRF24l01+.
  - transmitter on *LOW* power (observed results)
   1. Without capacitor in between VCC and GND 
    - active TX -> 1.2 mA
    - standby I -> 0.04 mA (26 uA in Datasheet)
    - power down -> 0.00 mA (DMM is not having capability to read upto nA) Theoratical values ( 900nA)
   2.  With 1uF capacitor 
    - active TX -> 2.1mA
    - standby I -> 1.72mA (26uA in Datasheet)
    - power down -> 1.68mA
   3.  With 0.1uF capacitor 
    - active TX -> 2.1mA
    - standby I -> 1.68mA (26uA in Datasheet)
    - power down -> 1.63mA 
---
## Day 8 (30th May 2018)
* #### STtarted Importing Rf24 C++ library library into ATMEL studio 7.0
* #### Problems faced while importing arduino sketch  directly to atmel studio 7.  
* #### Installed  Bootloader on Pro mini using Arduino nano as ISP .
* #### studied basics of avrdude commands.
* #### Burning of hex file in pro mini using avrdude.
---
## Day 9 (31th May 2018)
* #### Studied basic concept in  Embedded C++.
* #### Started for how to communicate between 2 transmitter and one receiver.
---
## Day 10 (1st june 2018)
* #### Established communication between 2 transmitter and 1 Reciever
* #### Studied Concept of pipe in nRF24L01 datasheet and related APIs.
* #### But still problem in differentiating data of 2 transmitter at receiver.
---
## Day 11 (2nd May 2018)
* #### Study about Atmega328p ports and related registers.
* #### SPI library of arduino study.
* #### Along with finding which arduino functions that is used by  RF24 library.
---
## Day 12 (5th june 2018)
* #### Written own embedded C code for pinmode and digital write function.
* #### Resolved issue of data differentiating of 2 transmitter using pipe address.
* #### Studied about timers in Atmega328p.
* #### Written code for UART in Embedded C.
## Day 13 (6th june 2018 )
* #### nRF24L01 code merging with Atmega328p low power mode .
* #### And testing of nrf+Atmega merged code in power down mode.
* #### Measurement of sleep mode (power down)current of nRF24L01 and Atmega328p on DSO using shunt Resistance.
---
## Day 14 (7th june 2018 )
* ####  Successfully Reading of fuse bits in atmega328p using stk500 programmer.
* ####  Studied more about fuse bits in Atmega and how to modify using AVRDude .
* #### Successfully uploaded Bootloader on ATmega16 using stk500 programmer.

---
## Day 15 (8th june 2018 )
* ####  Successfully Reading and modifying of fuse bits in atmega328p using stk500 programmer.
* ####  Started for understanding some useful concept in C++.
* ####  Started creating a library for own embeeded functions which are used by RF24 library.
---
## Day 16 (9th june 2018 )
* ####  Started modifying RF24_config,h file.
* #### Learned diffrent function used in that library like ,printf_p Positional parameters .
* #### Modified RF24_config,h file as required by Atmega328p.
---
## Day 17 (11th june 2018 )
* ####  Started learning the  C++ concept used by RF24.h and RF24.cpp
* ####  listed useful APIs used by RF24 class object in RF24.cpp file.
* ####  Started Removing unwanted part in RF24.cpp file for ATmega328p.
* ####  Along with this I listed the private and public member functions and variables.
---
## Day 18 (12th june 2018 )
* ####  Imported RF24.h,Rf24.cpp,RF24_config.h, SPI.h,SPI.cpp in Atmel
* ####  235 errors shown by ATMEL .
* ####  Imported gpio.h (written in Embedded by me) file in same project for replacement of arduino functions.
* ####  Replaced all arduino  functions in RF24,h and RF24.cpp file with function names in gpio.h 
* #### Included required header files in gpio.h file as required by SPI and RF24 files.
* #### Such As <stdint-gcc.h> <stdbool.h> <avr/pgmspace.h> etc.
* #### Error for multiple definitions for functions in gpio.h
* #### Created gpio.h (only declarations of functions) and gpio.c (with Function definitions) seperately.
---
## Day 19 (13th june 2018 )
* ####  Still there are errors in whole atmel project .
* ####  Studied about diffremt types of qualifiers in C/C++ like  *Volatile* ,*Static* .
* ####  Error for *Undefined refrence to function in gpio.c*
* #### Learned about how to import C file in C++ Project.
* #### After Successfully modifying RF24.cpp file whole whole project copilled with zero errors.
---
## Day 20 (14th june 2018 )
* ####  Tested code on transmitter side working fine but still error with Receiver side.
* ####  Debugging using what  the functions are doing while nrf24L01 in RX mode.
* ####  Studied about SPI in *ATmega328p* and *nRF24L01+* .
* ####  Written SPI.H and SPI.cpp for Atmega328p referring datasheet of ATmega328p.
* ####  But still some problem with transmitter and Receiver is not working.
---
## Day 21  (15th june 2018 )
* ####   I am absent because of Cough and cold.
---

## Day 22  (16th june 2018 )
* #### Finding whats wrong happening with Receivers.
* #### Receiver function which register modifies in NRF24L01+ and what it does accordingly debugging is done. 
* #### Debugging by testing is SPI library working properly by reading registers in NRF24L01+.
* #### Problem solved ,error in RF24.cpp file .
* #### Error in reading data in program space ,i.e.pgm_read_byte macro not working as required because of conflict in data types.
* #### Firmware for RF24 is ready to use in ATMEL both TX and RX working properly.
---
## Day 23  (18th june 2018 )
* ####  Read papers about how duty cycling is done in LOW-power WSN
* #### Studied about available WSN power consumption analysis.
---

## Day 24  (19th june 2018 )
* ####  Read papers about diffrent methods for synchronization in STAR network. ([refer](https://ieeexplore.ieee.org/abstract/document/5753777/))
* #### Referred papers about wireless synchronization 
1. RBS
2. TPSN
3. FTSP
---
## Day 25  (20th june 2018 )
* #### Studied more deeply about frame /packet format in NRF24L01+ from datasheet ([NRF24L01+](https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf))
* #### How data synchronization is obtained in Star network using inbuilt hardware in NRF24L01+
* #### Data synchronization by setting different ARD (Auto Re-transmission delay )in NRF24L01+.
* #### Tried implementation FTSP for network of two nodes with Receiver HUB also in sleep .
* #### It worked for one to one but algorithm is not working for 2 transmitters with local clock.
---
## Day 26  (21th june 2018 )
* #### Implemented network of 3 TX and one RX using ARD concept .
* #### created packet format for data transmission using only one byte for one sensor data.
* #### writing embedded code for above all this and implementation  successfully.
---
## Day 27  (22nd june 2018 )
* ## Progress presentation 2
---
## Day 28  (23rd june 2018 )
* #### writing embedded code for ADC read and conversion selecting proper clock source .
* ####  Watched video of prabhakar sir  ( *Design for IOT* )for LDO current consumption.
---

## Day 29-32 (25th june 2018 - 28th june 2018)
* #### Establishing handshaking between ESP32 and receiver.
* #### synchronization problem for serial communication because of local different clock sources .
* #### Putting ESP32 in sleep mode and waking up using external interrupt 0.
* #### There is issue in serial communication because  due to baud rate is very slow it takes time to data transfer.
* #### Uploaded  successfully dummy data of four nodes on Thingspeak cloud using esp32 and atmega328p.
* #### writing and testing of Serial communication methods in embedded for atmega328p in ATMEL studio.
---
## Day 33  (29th june 2018 )
* #### Implementing star network of four nodes and testing.
* #### Merging gateway receiver code with nrf receiver .
* #### Successfully uploaded data of four nodes with duty-cycling at TX side on Thingspeak cloud using ESP32.
---