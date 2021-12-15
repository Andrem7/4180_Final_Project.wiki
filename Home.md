Welcome to the 4180_Final_Project wiki!

# Ultrasonic Sensor Bot


**Team Members: _Andre Mbakwe and Jack Pearson_**

**Georgia Institute of Technology**

Watch our video presentation and demo:

Presentation (5min): ADDLINK

Demonstration (5min): ADDLINK

      PICTURE OF ME AND JACK WITH ROBOT

## Table of Content

* [Project Idea ](https://github.com/Andrem7/4180_Final_Project/wiki#project-idea)
* [Parts List ](https://github.com/Andrem7/4180_Final_Project/wiki#parts-list)
* [Schematic and Connection Guide](https://github.com/Andrem7/4180_Final_Project/wiki#schematic-and-connection-guide)
> * [Device Setup](https://github.com/Andrem7/4180_Final_Project/wiki#device-setup) 
> * [Schematic](https://github.com/Andrem7/4180_Final_Project/wiki#schematic) 
> * [Connection Table](https://github.com/Andrem7/4180_Final_Project/wiki#connection-table)
* [Source Code](https://github.com/Andrem7/4180_Final_Project/wiki#source-code)

## Project Idea 

This is a picture of bluetooth application control pad user to communicate with the robot
![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2011.02.02%20AM.png)

For The ECE 4180 Final Project we designed a smart robot. This self-driving uses an ultrasonic sensor to measure the distances in a room, given there are no obstacles in the way. This robot has several user interface capabilities using tools such as a LCD display, Speaker and bluetooth application. Using the bluetooth application it receives certain character patterns, which will enable the robot to select the unit mode and began scanning a room, it traverse its environment to estimate the square footage of the environment. In addition to mode section users can also control the movement of the robot using the control pads if wanted. Once the robot is done scanning the room it will then return to its initial location and report its calculations audibly through the speaker as well as through the bluetooth app. The LCD will be the face of the robot to display different facial expressions. 


![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%209.45.50%20AM.png)

  Block diagram of our device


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
  Top view of Bot 

![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2010.38.40%20AM.png)
  LCD Displaying the area 

![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%2010.38.30%20AM.png)
  Side view of robot 


A mbed LPC 1768 microcontroller is used to control all the components. The 2 controls the movement of the robot. An ultrasonic is placed is placed at the front of the robot to measure the distance. A breadboard, consisting of an uLCD screen, Adafruit Bluefruit LE breakout, a speaker, SD card reader, motor driver, and class D audio amp is taped on top of the chassis.

### Schematic 
![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%209.34.12%20AM.png)

### Connection Table

![](https://github.com/Andrem7/4180_Final_Project/blob/main/wiki_images/Screen%20Shot%202021-12-15%20at%207.02.34%20AM.png )

## Source Code 
All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to included all the libraries.

main.cpp:

ADD CODE 


