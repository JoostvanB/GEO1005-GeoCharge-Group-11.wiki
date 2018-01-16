# GEOCharge

GEOCharge is the latest city planning tool to assist city-planners to determine the best position for future charging spots for electric vehicles.

Developers:\
Joost van Berckel             4258037\
Juan David Godoy Landínez     4626222\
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

## User Guide

Overview tab 

Once the user opens the plugin, the sample data for the city of Rotterdam is loaded automatically. The button "Load Project" allows the user to load the project of its preference. The overview tab is a tool for the planner to visualize the data layers mentioned before. The visibility of each of the layers can be changed by checking or unchecking the boxes. Since the demand of charging spots and the average household income are both represented with a color map, these two layers cannot be shown simultaneously. 

Scenarios tab

The planner needs to decide where the future charging spots will be located. For this, the user can create what is called a scenario; layers which save coordinates and data with possible future charging spots. The scenarios tab lets the user create and delete these layers. Besides, the tab also offers the option to add and erase specific points from each of the layers. To create a new scenario and add points to its layer, the following instructions must be followed. 

- Press 'Create Scenario' and write a name for the scenario in the popup window
- Press 'Add Points' and select as many potential spots as necessary
- Press 'Confirm' when all the spots have been chosen
- Press 'Save scenarios' to make a backup of the scenario's created

To delete points from a layer:

- Press 'Delete Points' and select the points to erase
- Press 'Confirm' when all the spots have been chosen
- Press 'Save scenarios' to make a backup of the scenario's created

The Scenarios Tab also creates a table with all the information for each of the points in the layer. It includes its position, demand of charging spots and average household income in the area. This table can be visualized in the the table view panel on the bottom of the tab or as a csv file in the automatically created 'QGIS files' folder under the name of 'attrtable.csv'.

Analysis tab

In the analysis tab, the user is able to compare two potential charging spots. These spots can only be chosen when the planner has created a scenario in the previous tab. Furthermore, the results are shown in the tab ‘results’. The following instructions are needed to set up the analysis:
- Press 'Choose point' and choose a point from your scenario in the map
- Press 'confirm'
- Press ‘Choose point’ again and press ‘confirm’
- Press button 'Analyze' and go to tab 'results' for the visualisation

Results tab

The visualisation of the analysis will be shown in the tab ‘Results’. Two graphs with several statistics of the two potential charging spots are saved (in the QGIS files folder) and demonstrated. The left side of the two charts (in blue) shows the following statistics of the spots:
- Average household income in the area (1)
- The Distance to the closest Point of Interest (2)
- Number of Points of Interest within 200m radius (3)

The right side of the graphs (in red) displays the following attributes of the spots:
- Average occupation of closest charging spot (4)
- Demand of the charging spots (5)
- Distance to closest charging spot (6)

The graphs display a butterfly. The wider the wings of the butterfly, the more suitable a potential charging spot. An example is shown in the following picture. 
![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/AnalysisPlot.png)
## Selected use case and workflow

- Rotterdam (wants to be this green city with lots of EV, EG, people are not allowed to get into the city with a environment unfriendly car.
- 4 areas

## Flowchart of the SDSS

![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/FlowDiagram.jpg)

## UML Diagram
![](https://github.com/JoostvanB/GEO1005-GeoCharge-Group-11/blob/master/Images/DataModel.jpg)

