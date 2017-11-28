# GEOCharge

GEOCharge is the latest useful navigating-app to be able to locate the charging station closest to your destination. Moreover, this tool can be used by city planners to determine the best position for future charging spots.

## Story

Imagine you are a person driving an electrical car to a destination in the city. You want to park your car close to your destination and charge it. You open the app and define your final destination and the app provides information about the closest available charging point. The app gives you the best route to get there. You just worry about driving your car to the spot. 

The planner receives the information provided by the users and can determine the best location for additional charging spots in the future. The planner sees a map with the places where people are choosing their destinations and the amount of available charging spots. The planner can see the critical spots where the capacity is overloaded and decide where to put new charging stations (see example picture of application screen below). 

## Vehicle user perspective

- The SDSS asks the user for its destinaton spot. The user can either write the address directly or choose the spot in the map.
- The SDSS suggests a definite number (user preference) of the closest available charging stations. 
- The user chooses one of the available spots. 
- The SDSS suggests the best route to the selected station. 

## Planner perspective

- The map shows the current available spots and the areas where the demand is high and supply is low (under a radius specified by the user).
-  The app suggests several areas where aditional charging spots might be needed. This is done by some algorithm such that the app analyzes the distance between charging spots and the demanded areas (see example picture of application screen below).
- The user should be able to click on one of the suggested areas to get additional information such as the demand and distance to the closest charging spot (see example picture of application screen below).

## Flowchart of the SDSS

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/FlowDiagram.jpg)

## Application screen

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/Slide2.JPG)

## Final remarks

- It might be best to focus on the "Planner perspective" instead of developing two different apps.
- The algorithm should not just look for the highest demand, but also for critical locations in a map where the supply of charging spots is low.
- Not quite figured out how to simulate the data coming from the electric car drivers.

Juan David Godoy Landínez 4626222
Joost van Berckel 4258037
