Welcome to the 4180_Final_Project wiki!

# Ultrasonic Sensor Bot


**Team Members: _Andre Mbakwe and Jack Pearson_**

**Georgia Institute of Technology**

Watch our video presentation and demo:

Presentation (5min): https://docs.google.com/presentation/d/1tvGL4RcJ8XOIgn2JMuMQILD6sAkKWvPi0f93dPDS5xI/edit?usp=sharing

Demonstration: https://youtu.be/obv9EB1ResM

      ![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%203.05.26%20PM.png)

## Table of Content

* [Project Idea ](https://github.com/Andrem7/4180_Final_Project/wiki#project-idea)
* [Parts List ](https://github.com/Andrem7/4180_Final_Project/wiki#parts-list)
* [Schematic and Connection Guide](https://github.com/Andrem7/4180_Final_Project/wiki#schematic-and-connection-guide)
> * [Device Setup](https://github.com/Andrem7/4180_Final_Project/wiki#device-setup) 
> * [Schematic](https://github.com/Andrem7/4180_Final_Project/wiki#schematic) 
> * [Connection Table](https://github.com/Andrem7/4180_Final_Project/wiki#connection-table)
* [Source Code](https://github.com/Andrem7/4180_Final_Project/wiki#source-code)

## Project Idea 


For The ECE 4180 Final Project we designed a square distance calculating robot. The motivation for this project was to utilize only components through class kit, the robot chassis/motor, and a sensor device. This robot has several user interface tools: LCD display and Bluetooth application. The Bluetooth application is used to pick a metric calculation (mm^2,cm^2,ft^2) and also start the calculation process. In addition, the robot features a free mode which allows for movement control using the Bluetooth control pad if wanted. 

Notes:
   -there is some inherent error with the sonar sensor
   -material texture influence
   -sD card / Speaker functionality is not currently running due to mBed Library issues


![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2011.02.02%20AM.png)
  Figure 1. Bluetooth application control pad


![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%209.45.50%20AM.png)

  Figure 2. Block diagram of our device


## Parts List 
Electronics:

* [Mbed LPC1768](https://www.sparkfun.com/products/9564)
* [Power Supply](https://www.digikey.com/en/products/detail/würth-elektronik/694106301002/5047522?utm_adgroup=Barrel%20-%20Power%20Connectors&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_Product_Connectors%2C%20Interconnects_NEW&utm_term=&utm_content=Barrel%20-%20Power%20Connectors&gclid=Cj0KCQiAweaNBhDEARIsAJ5hwbd04dW3hTOnaLmgcFhLxPw-j9jrzHF6J21OmOz4YOrgEqBNaurTjJkaAoOIEALw_wcB)
* [Speaker ](https://www.sparkfun.com/products/11089)
* [Adafruit Bluefruit LE ](https://www.adafruit.com/product/2479)
* [SparkFun Motor Driver](https://www.digikey.com/en/products/detail/sparkfun-electronics/ROB-14450/7915576?s=N4IgjCBcoLQBxVAYygMwIYBsDOBTANCAPZQDa4ArAGwIC6AvvYQExkgBKA8gEIxgAs-CgAYQDIA)
* [Ultrasonic Distance Sensor](https://www.sparkfun.com/products/15569)
* [SD Card Breakout](https://www.sparkfun.com/products/12941)
* [LCD Display](https://www.sparkfun.com/products/11377)
* [Class D Audio Amp Breakout](https://www.sparkfun.com/products/11044)
* [ Potentiometer ](https://www.sparkfun.com/products/9806)
* [Portable Charger ](https://us.anker.com/products/a1109?currency=USD&variant=37437604724886&utm_source=google&utm_medium=shopping&utm_campaign=us_anker_conversion_alltime_shopping_powerbank_purchase_ost&utm_content=AnkerPB&utm_term=%7B12229596197%7D_%7B116039376166%7D_%7B495749035084%7D&gclid=Cj0KCQiAweaNBhDEARIsAJ5hwbe37YFHBaNe8EcjIyZaa0ZZWbz2aA1dmOqV8ZE3NxUJ0-sj1ALtUXYaAryvEALw_wcB)
* [4x AA Alkaline Battery](https://www.sparkfun.com/products/15201)

Non-Electronics: 

* [Shadow Chassis ](https://www.sparkfun.com/products/13301)
* [Wheel](https://www.sparkfun.com/products/13259)

## Schematic and Connection Guide

### Device Setup
Here's a few pictures of our fully assembled device. 


![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2010.37.35%20AM.png) 
  Image 1. Top view of Bot 

![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2010.38.40%20AM.png)
  Image 2. LCD Displaying the area 

![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2010.38.30%20AM.png)
  Image 3. Side view of robot 


A mbed LPC 1768 microcontroller is used to control all the components. The 2 motors control the movement of the robot. An ultrasonic sensor is placed at the front of the robot to measure the distance. A breadboard, consisting of an uLCD screen, Adafruit Bluefruit LE breakout, a speaker, SD card reader, motor driver, and class D audio amp is taped on top of the chassis.

### Schematic 
![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%209.34.12%20AM.png)

### Connection Table

![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%207.02.34%20AM.png )

## Source Code 
All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to included all the libraries.

main.cpp:

ADD CODE 


