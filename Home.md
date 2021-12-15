Welcome to the 4180_Final_Project wiki!

# Ultrasonic Sensor Bot


Team Members: Andre Mbakwe and Jack Pearson

Georgia Institute of Technology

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
* [Future of Project ](https://github.com/Andrem7/4180_Final_Project/wiki#future-direction)

## Project Idea 

This is a picture of an Epipremnum(a.k.a, Devil's Ivy) that we bought from Ikea to serve as the model for our project's demonstration.

Add photo of robot

We love our desk plants: They make our room prettier, and they make us feel good when we look at them. However, sometimes we're simply too busy to spend time taking care of our green friends, because let's face it: If we had more time, we'd get a dog instead. Nevertheless, plants are living things so it deserves our love, or, our smart device's love.

Our idea for the ECE-4180(Fall 2020)'s final project is to build a smart desk gardening solution. This is a smart machine that takes care of user’s indoor plant. It is an automated device that it controlled by two Mbed microcontrollers: one controls two motors and the other one controls other functions. It blocks direct sunlight when the ambient light level is too intense, and provide additional light when there's not enough sunlight. It has a water level sensor attached to a water container. When the water level is low, it alerts the homeowner by sounding an alarm and light up a warning light, urging them to refill. It senses the soil moisture level twice a day: When the moisture level is low, it waters the plant by controlling a pipe attached to the water container. It has an easy-to-use user interface consisted of a LCD screen and six pushbuttons, which displays the environmental values (light level, soil moisture level, and water level) and allows users to set desired light level and moisture level based on the species of their plant.

photo of block diagram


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

ADD PHOTOS 

Two mbed LPC 1768 microcontrollers are used to control all the components. Servo 1 controls the pipe that allows water to flow through and water the flower.Servo 2 is attached to a cardboard, which functions as a shade. A water level sensor is taped onto the inner wall of a water container using waterproof tape. An ambient light sensor is placed facing the window to sense the sunlight level. A breadboard, consisting of an uLCD screen, six push buttons, and a speaker, is sticked onto the side of the self.

### Schematic 
ADD SCHEMATIC 

### Connection Table

ADD CONNECTION TABLE 


## Source Code 
All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to included all the libraries.

main.cpp:

ADD CODE 

## Future of Project
