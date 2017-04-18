Wassup it's ya boi harry right _here_ **right** **_here_**
das some **_`goooood shit`_**

Table of Contents:
Welcome-Intro
Preparing a 3D Model
Slicing
Using 3D Printer
Troubleshooting


I recommend reading the entire page if you don't know what you're doing.  
But if you can't do that, at least read these **shortened instructions**:

- Make sure the extruder is not so low that it scratches the print bed on the first layer!
- The "default" material is PLA, set to print at about 200C.
- Do not alter the mechanics of the printer, adjust the bed or endstops, unless you know what you are doing. A shift of 1mm in the bed will be reflected in the print.

To print an object:  
1. Plug in, or supply power to the Printer.
1. Open **Repetier-Host** on the computer next to the printer.
1. Load your .STL model into Repetier Host
1. Click Slice to convert the model to g-code.
1. Check that there is enough filament to complete your print.
1. Press Print in Repetier-Host to execute the g-code.
1. Watch the first few layers very closely to make sure they print successfully.
1. Carefully remove your print when finished, taking care to leave a clean bed for the next user.

# Introduction
A very surface-level explanation of what a 3D printing machine does, is it creates a physical object by adding and fusing material, building in layers. There are 3D printers that fuse metal powders with high temperatures, cure liquid plastic resin with UV light, or chemically solidify plastic pellets. However, the cheapest and easiest method to work with is extruding liquid plastic out of a small heated nozzle, and cooling it to a solid with a spot fan. This is the type of printer that MAKE has at the time being, and this page will focus on how to use it.  
3D Printing is a very time consuming hobby. The nozzle is 0.4mm in diameter, so it can only extrude a few cubic microliters of plastic per second.  
Printing time scales linearly with volume, but volume scales cubically, e.g. a 2cm cube has 8 times the volume of a 1cm cube. Do not be surprised if you have to leave the printer running overnight for a large model.  
Lastly, 3D printing is a very precise operation. A decent looking printed object requires the 3D printer to maintain 0.05mm accuracy for several hours. Therefore, the parts that the machine is made from have very tight tolerances. Do your best to respect the craftsmanship and do not put unnecessary stress on the 3D printer.  
# Preparation
## 3D Models
### Getting one
There are many internet repositories full of printable files, ready to go. Before you go through the effort of creating your own model, check out [Thingiverse](www.thingiverse.com) to see if they have what you’re looking for. If you want to create your own model, the file must be in **STL format**. (Some slicer programs can understand other formats, but only because they can convert it to .STL in application.) Lastly, the model must be _manifold_ (with no holes in the surface, a defined inside and outside, i.e. watertight).
### Size < 200m^3
The dimensions of the printable area in the 3D printer are about **200mm^3**, or an 8 inch cube. If you need to create something larger, consider splitting it up into parts.
### Overhangs and Bridges
Another limitation to consider is bridging and overhanging parts. Since a 3D printer builds an object from the bottom up, extreme overhangs and unsupported flat surfaces may sag. As a general rule of thumb, an **overhang** of more than **45 degrees** from the vertical axis, and bridges longer than a few centimeters, require support. It is possible to print a **support** structure; temporary lattices meant to be a base to build upon during printing. If needed, enable this option in the slicing program.

# Slicing program
Just like there are different word processors, coding editors, or 3D modelling programs, there are many applications that can communicate with the 3D printer, to convert a model into instructions that the printer executes. This wiki focuses on using **Repetier-Host**. 

Start Repetier-Host and load your model with File>Load or the “plus” icon in the top left.  
Position the model: scale, shift, or rotate the model for optimal printing.  
Printing settings: there is a default profile that has been set to what I believe to be the optimal settings [make sure you customize that thing harry]
Customize the print settings if necessary:
Infill Density - Objects are not usually printed solid, to save time and resources. The infill density is how thick the interior lattice is. Higher density means higher strength in the finished object, but longer print time too.
Layer Height -
Shell width -
Temperature -
Nozzle - 
Bed -
Speed -
Now, actually turning on the 3d printer
Make sure there is nothing on the printer when you begin. The printer could move when you turn it on.
The power plug is on the wall
Click start on the slicing program and let it rip son
Watch the first few layers very, very closely
Watch the remaining 8 hours occasionally
Remove print
Let it cool down, move the head out of the way
Carefully chisel the bottom
Troubleshooting: why does it look like shit?
Checklist:
Clean, level bed
First layer height is about 1 paper thickness
Extruder temperature is appropriate for material
First layer won’t stick?
Level Bed
First layer height: too high, too low?
Clean bed
Extruder temperature
Bed temperature
Warping
Bed temperature
Stringing
Retraction amount

