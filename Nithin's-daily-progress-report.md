## Day 1 (31st May 2018)

Discussed about the till date work done with my colleagues 

---
## Day 2 (1st June 2018)

1) What is wireless mesh networks ?
- The wireless mesh network topology developed at MIT for industrial control and sensing is a point-to-point-to-point, or peer-to-peer, system called an ad hoc, multi hop network. A node can send and receive messages, and in a mesh network, 
a node also functions as a router and can relay messages for its neighbors. Through the relaying process, a packet of wireless data will find its way to its destination, passing through intermediate nodes with reliable communication links.
- Refer ([Link](https://www.sensorsmag.com/components/wireless-mesh-networks))

2) Gathered information about the Core Components:-
 
 **nRF24L01** 
- Overview of **nRF24L01** Refer ([link](https://www.sparkfun.com/datasheets/Components/nRF24L01_prelim_prod_spec_1_2.pdf))
- What is **data pipes** while programming for nRF24L01 module? 
- How to configure address of all 6 data pipes for different nodes Refer page no. 17 & 18 ([link](https://www.sparkfun.com/datasheets/Components/nRF24L01_prelim_prod_spec_1_2.pdf))   
- Overview of **Atmega328p** Refer ([link](https://www.google.co.in/url?sa=t&source=web&rct=j&url=http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-42735-8-bit-AVR-Microcontroller-ATmega328-328P_Datasheet.pdf&ved=2ahUKEwiG3eTGk7fbAhUGLo8KHT-eBGYQFjABegQIAxAB&usg=AOvVaw19jM_ZlrC2jxLbo5nG5S4Y )) 
---
## Day 3 (2nd June 2018)
- Gone through few research papers related to Wireless sensor network
-Research paper of **Overview of Wireless mesh networks** ([link](https://www.researchgate.net/profile/M_F_M_Salleh/publication/275594880_Overview_of_Wireless_Mesh_Networks/links/558a2aaa08ae9076016fbb80/Overview-of-Wireless-Mesh-Networks.pdf?origin=publication_detail))
- Research paper of **Low cost sensor node for wireless sensor network** ([link](https://www.researchgate.net/profile/Edison_Pignaton_de_Freitas/publication/234127700_Namimote_A_Low-Cost_Sensor_Node_for_Wireless_Sensor_Networks/links/02e7e525f3da2e0cb0000000/Namimote-A-Low-Cost-Sensor-Node-for-Wireless-Sensor-Networks.pdf?origin=publication_detail))
  - Research paper of **Design and Implementation of a Low Cost Wireless Sensor Network using 
Arduino and nRF24L01(+)** ([link](https://www.google.co.in/url?sa=t&source=web&rct=j&url=http://www.ijsret.org/pdf/121571.pdf&ved=2ahUKEwja6pvglrfbAhUKpY8KHXawBdgQFjAEegQIAhAB&usg=AOvVaw2ieCeAYZEbi_OjxTF_7dHA))
- Made an immense effort to understand the essential libraries 
  - **RF24** ([link](https://tmrh20.github.io/RF24/))
  - **RF24Mesh** ([link](http://tmrh20.github.io/RF24Mesh/))

---
## Day 4 (5th June 2018)
   - Continued to understand RF24 library
     - Extracted necessary data from the RF24 library 
   - Watched few video tutorials on Youtube based on mesh networking
     - How to use RF24Mesh library in mesh networking of nRF24L01
   - Referred some example codes for the same.
---
## Day 5 (6th June 2018)
   - Tried to develop a simple transmitter code and receiver code on my own, but unfortunately the code didn't worked..!
     - But finally I debugged it and made it work.
   - Made a network of 3 nodes communicating peer-to-peer with each other in mesh network.
     - The code was not working properly
     - The transmitted data was not able to reach the destination end receiver point it was lost in between while transmitted from 2nd node to 3rd node.
---
## Day 6 (7th June 2018)
   - After facing numerous errors in the above code finally was able to make that code work.
   - Resolved all problems and developed a mesh network using 3 nRF24L01 modules.
 ---
## Day 7 (8th June 2018)
   - Researched about how to differentiate different data from multiple nodes.
   - Build a basic code to differentiate different data at receiver end using a basic logic of if else.
   - That logic was able to differentiate only two different data which is received. So it was getting complicated for 
     more number of data's.
---
## Day 8 (9th June 2018)
   - Build a logic which was able to differentiate 4 different nodes but there was a problem of time synchronization 
     because sometimes some of the packets was not received at the receiver end or was received late with an unnecessary 
     delay.
   - It was a difficult challenge to synchronize time in that logic..
   - Studied some research papers for solving time synchronization problem ([link](http://journals.sagepub.com/doi/pdf/10.1155/2013/192128))   
---
## Day 9 (11th June 2018)
   - The if else logic was inconvenient and not at all user-friendly so shifted to another idea of data parsing method at 
     the receiver end. 
   - For data parsing the data must be stored in a string which i was not knowing.
   - Then i learnt how to make a string along with storing a data in a string.
---
## Day 10 (12th June 2018)
   - Build a code of transmitter using string to store data but it didn't worked.
   - Solved the errors of transmitter code and tried to transmit data in a string.
   - Prepared a transmitter and receiver code using string.
---
## Day 11 (13th June 2018)
   - By taking the reference of the example codes given in the arduino library gathered knowledge about how to append a 
     string. 
   - Also learnt about concatenating two strings.
   - Build and implemented a mesh network of using 4 **nRF24L01**. 
## Day 12 (14th June 2018)
   - Referred RF24Network Library for building a user friendly network and reliable too.
   - Studied few articles online about how to send packets in most efficient method.
--- 
## Day 13 (15th June 2018)
   - Build a program to take analog voltage reading for battery level indication.
   - And tried to send that data through a mesh network from one end node to another end node.
   - But there was a error while taking those float values into a string.
   - So firstly it was converted into character then into a string using dtostrf() function 
     for ex:: dtostrf(data, 4, 4, sen1) where data is the address where float value is stored and first "4" is length of 
     value, next "4" is for the precision and last sen1 is nothing but the string containing the float value.
---
## Day 14 (16 June 2018)
   - Interfaced dht22 digital temperature sensor but the library was having some error in it.
   - Some of the files was missing in its library so debugged that error by downloading the required files.
   - Took the reading of temperature and humidity using DHT.h library
   - Developed a packet form for data transmission.
   - It would in like Starting with a particular node id and ending with a special character in between our sensor data 
     seperated by "|"
---
## Day 15 (18 June 2018) 
   - Build a code for 3 node mesh network which consist of one transmitter, one transceiver and one end receiver 
     each nodes i.e., transmitter and transceiver will send individual packets of its own and the end receiver 
     will receive both the packets and identify which data belongs to which transmitter.
   - Started working on esp32 dev module for using it as a gateway for uploading data on the thingspeak cloud
   - Referred the ([datasheet](https://www.google.com/url?sa=t&source=web&rct=j&url=https://espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf&ved=2ahUKEwit383H6ODbAhVMfSsKHbXhAawQFjAAegQIAhAB&usg=AOvVaw36NvMsK4MvrPdxjJU_rLR3)) of the module.
---
## Day 16 (19 June 2018)
   - Researched about how to log data into the cloud using espressif esp32 libraries 
   - Installed necessary libraries and boards in Arduino IDE
   - Referred some video tutorials by ANDREAS SPIESS on YouTube based on getting started with esp32 ([video](https://youtu.be/jhjZZkKupk8))
   - Referred few examples given in the arduino IDE and few blogs of Andreas Spiess on github.
   - Build a code for uploading real time data into the thingspeak cloud but unfortunately the code didn't worked. As I was not knowing about how to initialize thingspeak library in the cloud ([video](https://youtu.be/AK4Lp1Ko0l8))
   - After solving all the errors present in the code I successfully uploaded real time data into the thingspeak 
     cloud.