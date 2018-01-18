# GEOCharge

GEOCharge is the latest city planning tool to assist city-planners to determine the best position for future charging spots for electric vehicles.

Developers:\
Joost van Berckel             4258037\
Juan David Godoy Landínez     4626222
## Requirements

- Make sure you have installed pandas to use the plugin. Go to your OSGeo4W Shell and type: pip install pandas
- Works on versions 2.18.14 and 2.8.18 of QGIS

## Concept

The planner uses this app to determine the best location for additional charging spots in the future. The app needs data from a navigation app (for example PlugShare) as an input. The planner can see several layers to identify the critical spots to help him decide. The following layers are included:
- General information (roads, public transportation, water etc.)
- Location of current charging spots
- Demand of charging spots for electric vehicles per area
- Points of interest (E.G. hospitals)
- Average income per area

With the help of this information, the planner can create scenarios in which new charging spots are created. The application provides the planner with several tools to compare scenarios and make its decision.

The next section gives a step by step guide of the application GeoCharge. 

## Selected use case and workflow

- Rotterdam (wants to be this green city with lots of EV, EG, people are not allowed to get into the city with a environment unfriendly car.
- 4 areas

## Flowchart of the SDSS

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/FlowDiagram.jpg)

## UML Diagram
![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/DataModel.jpg)

