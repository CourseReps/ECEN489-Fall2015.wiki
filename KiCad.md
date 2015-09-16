#KiCad EDA
KiCad is an open source, cross platform EDA (electronic design automation) software suite, providing tools to design a PCB (printed circuit board) from schematic to layout to gerber files to be fabricated. [Download the latest version of KiCad for your OS here.](http://kicad-pcb.org/download/)

##PCB Design Process
The design process for a PCB was roughly outlined in the intro - schematic, layout, fabrication. This tutorial is meant to guide and give some helpful hints through the schematic and layout parts using KiCad to get everything ready for fabrication.

The KiCad software suite does a good job of keeping everything in one place and streamlining the whole design process. The first thing to do is to create a new project, then jump into Eeschema.

![KiCad main screen](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/Cooper95/KiCad/Tutorial/Pictures/KiCad_Main.png)

###Eeschema
Eeschema is KiCad's schematic editor. It's fairly similar to most schematic editors, the biggest learning curve is learning the hotkeys and shortcuts to edit it the way you want. Pressing ? in Eeschema will bring up a list of all of the hotkeys for editing, some of the most common ones are c to copy, g to drag, r to rotate, x/y to flip and Del to delete. One of the unique things is power flags. Eeschema wants a PWR_FLAG attached to any pin that is going to be driven with power (including ground), and a no connect flag to any intentionally unconnected pins.

EESCHEMA SCREENSHOT

After you are done creating your schematic, the next steps are hitting these design flow buttons from left to right:

DESIGN FLOW PICTURE

The first button is annotate, it automatically annotates all components in the schematic.

The next button is ERC (electronic rules check) to make sure your schematic is possible to create.

Then you generate the Netlist, a file defining what pins are connected to what.

A BOM isn't necessary, and footprint editor shouldn't be unless you're using a custom part.

The next step is running Cvpcb, this will associate all of your components with footprints for layout. This tool will have a list of components and applicable footprints. You can select a footprint and hit the "View Selected Footprint" button to look at the footprint in the editor and confirm that it is the correct footprint for the component you're using.

CVPCB PICTURE

Once you've run CvPcb, regenerate the netlist to include the associated footprints.

Then next step is hitting the Pcbnew button, which will take you to KiCad's layout tool.

###PcbNew
Read Netlist
Place components
Create board outline
Draw traces/vias
Generate gerber and drill files
###GerbView
[tutorials](http://kicad-pcb.org/help/tutorials/#_tutorials_in_english)
