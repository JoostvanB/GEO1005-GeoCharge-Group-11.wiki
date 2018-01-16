# GEOCharge

GEOCharge is the latest city planning tool to assist city-planners to determine the best position for future charging spots for electric vehicles.

## Concept

The planner uses this app to determine the best location for additional charging spots in the future. The app needs data from a navigation app (for example PlugShare) as an input. The planner can see several layers to identify the critical spots to help him decide. The following layers are included:
- General information (roads, public transportation, water etc.)
- Location of current charging spots
- Demand of charging spots for electric vehicles per area
- Points of interest (E.G. hospitals)
- Average income per area

With the help of this information, the planner can create scenarios in which new charging spots are created. The application provides the planner with several tools to compare scenarios and make its decision.

## Planner perspective

The app provides the city planner with several views (see application screen 1). For example:
- A map shows the current available spots and the areas where the demand is high and supply is low (under a radius specified by the user). 
- A map shows information with several points of interest (hospitals, schools) in combination with the demand (destinations).
- A map shows household income levels in combination with demand.
- A map shows areas where the electrical network is sufficient (or not) to built additional charging spots in combination with the demand.

Possible feature of the app (we have to figure out if this is possible with QGIS):
-  The app suggests several areas where aditional charging spots might be needed. This is done by some algorithm such that the app analyzes the distance between charging spots and the demanded areas (see example picture of application screen 2 below).
- The user should be able to click on one of the suggested areas to get additional information such as the demand and distance to the closest charging spot (see example picture of application screen 2 below).

## Flowchart of the SDSS

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/FlowDiagram.jpg)

## UML Diagram
![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/DataModel.jpg)
## Application screen 1

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/views.JPG)

## Application screen 2 (possible feature)

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/Slide2.JPG)

## Analysis

The user has a definite budget to choose where to place new charging spots. The program provides the user with all the layers of information mentioned in the story section. The user can choose a point in the map as a tentative new charging station. Once he chooses this spot, the program provides the city planner with additional information such as:

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/AnalysisTable.png)

## User Guide

Make sure you have installed pandas to use the plugin. Go to your command window and type: pip install pandas

Works on 2.8.14 qgis

## Remarks/questions for next session

- Add electrical network. Discuss UML
- How to set up the attributes
- How are electrical networks measured.
- In the github, you can find the QGIS project containing a clipped version with the following neighbourhoods:
Noord
Delfshaven
Centrum
Kralingen Crooswijk
- Explain analysis

Juan David Godoy Landínez 4626222
Joost van Berckel 4258037
