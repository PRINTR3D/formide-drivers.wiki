# What is G-code?
G-code (also RS-274), which has many variants, is the common name for the most widely used numerical control (NC) programming language. It is used mainly in computer-aided manufacturing for controlling automated machine tools. G-code is sometimes called G programming language.

In fundamental terms, G-code is a language in which people tell computerized machine tools how to make something. The how is defined by instructions on where to move, how fast to move, and through what path to move. For a 3D printer this might mean; move the extruder along a path with a certain speed, extrude a given amount of material, retract extruder, switch extruder, set fan speed, set bed temperature, etc.

The 3D printer follows the G-code instructions to lay down successive layers (Fused deposition modelling, FDM) of liquid, powder, paper or sheet material to build the model from a series of cross sections. Materials such as plastic, sand, metal, or even chocolate can be used through a print nozzle. These layers (or slices), which correspond to the virtual cross sections from the 3D model, are joined or automatically fused to create the final shape. Depending on what the printer is making, the process could take up to minutes or days. The primary advantage of this technique is its ability to create almost any shape or geometric feature.

> Formide Drivers support the firmwares: Marlin, Repetier and RepRap

An overview of commonly used G-code commands can be found on the [wiki](http://reprap.org/wiki/G-code) of the RepRap Community.