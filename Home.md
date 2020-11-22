# Welcome to the OpenSourcePhyDesign wiki!

## **Introduction to IC Design Components & Open-Source EDA tools**

From RTL to GDS flow we can use following EDA tools:

* 1st step: Logic Synthesis: 
In this step RTL netlist and specification is converted to a synthesizable netlist consisting of logic gates and flip flops. 
**Yosys** Open Synthesis tool is open source tool for logic synthesis.

* 2nd step: Floorplanning:
After receiving the synthesized netlist you place the pre-placed cells, do power planning.

* 3rd step: Placement:
Do the placement as per decided floorplan.

* 4th step: CTS (Clock tree synthesis):
Clock is routed such that you get zero skew or skew defined by he designer.

* **Graywolf** is open source tool which does floorplanning, placement and CTS.

* 4th step: Routing:
All the components placed during placement are routed. Different styles of routings can be used such as maze routing.
**Qrouter** is the open source tool that does routing.

After each step mentioned about you have to do STA (Static timing analysis)
This analyzes signals after each steps so that we don't have any surprises at final netlist sign off.
**Opentimer** is open source tool for STA

**Magic Layout Viewer** : is open source layout editor. This can be used after CTS or placement or routing to view and do drc corrections to the layout.

**ngSpice**: Open source tool to do spice simulation on the netlist extracted from Magic tool. To do pre and post layout simulation on the netlist.

**eSim**: Open source schematic editor tool.

![Open Source EDA Tools](file:///C:/Users/Ashish/Downloads/RISC-V%20SOC%20Physical%20Design%20Workshop/images/image28.png)


