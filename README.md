# My Custom Keyboard: Overview

This is a fully custom 55-key split mechanical keyboard built from scratch, from the PCB to the 3D-printed case, developed with the support of Hack Club Program Keeb and Fabricate. 
I came into this project with almost no knowledge of how a keyboard works or the parts it consisted of, and over this two-month journey, I learned how to make all the components that make up a functional keyboard.

## Features
- Unique split keyboard layout
- Ergonomic ortholinear and column-staggered keys
- RJ45 socket connecting the two sides that supports hot-plugging
- 3D-printed top mount case with a base, plate, and top frame
- QMK firmware support with 3 custom layers

## Why I Built It

I've been wanting a split keyboard for a while after typing for hours on my laptop and experiencing hand pain and cramps. Mechanical keyboards have always appealed to me, and Hack Club's programs were a great opportunity for me to build my own while learning the inner workings of a keyboard. I also liked the idea of how customizable my own keyboard would be as I could code what each key does instead of relying on the built-in functionality.

## What I Learned

Again, I came into this endeavor with no idea what a switch even was, so I most likely learned more from building this keyboard than in any of my year-long classes at school. 

I learned ...
- What a PCB actually does and its relation to a microcontroller
- How to make a PCB from scratch
- How to use Onshape and how to 3D-design with parametric modeling
- The different parts of a keyboard (switches, diodes, stabilizers, sockets, microcontroller, etc.)
- The software that makes your computer actually recognize and process keyboard input
- How to write the software and tailor it to my design
    - The relation between keymaps.c, keyboard.h, and info.json was particularly interesting; I didn't know that the matrix in info.json was based on the physical positioning of the switches

## Challenges

The biggest challenge was definitely getting used to the applications (KiCad and Onshape) and their workflow. Not understanding the right sequence and way to do things, even with the help of Keeb's guide, cost me many hours of redoing things and searching into the depths of the internet to fix.

  For KiCad, I didn't really finalize my layout on the schematic before moving onto the PCB editor and also put my left and right PCB on the same project, which went against KiCad's method of designing PCBs. I spent a lot of time moving the right PCB into a new project but still had to redo most of it.

  For Onshape, I had no idea how to properly constrain my sketches, and my first iterations were filled with haphazard lengths and angles. I probably redid my sketch 10 times while designing the case. I do feel proud now in how far I've come in CADing since the beginning, and my sketches are much cleaner now.

# Keyboard Overview

## Schematic
### Left schematic
<img src="photos/final left schematic.png" width="80%">

### Right schematic
<img src="photos/final right schematic.png" width="80%">

## PCB
<img src="photos/revised_left_pcb.png" width="80%">
<img src="photos/revised_right_pcb.png" width="80%">

### 3D view
|left view|right view|
| --- | --- |
| <img src="photos/kicad left 3D viewer front.png"> | <img src="photos/kicad right 3D viewer front.png"> |


## Case
### Source Files with assembly
[Left case](https://cad.onshape.com/documents/fa5fa6360693a03673871f09/w/25126f85bd3960f5f28efbb0/e/a26264de4874828cfd9f79df)
<br>
[Right case](https://cad.onshape.com/documents/7974a6f7da6a72532531c1a5/w/41404eed9ec4bb1b23890a85/e/6bf59948800cdff92a9d456b)

### Left Case
<img src="photos/final_case/left_case.png" width="80%">
<img src="photos/final_case/left_base.png" width="50%"> 
<img src="photos/final_case/left_plate.png" width="50%"> 
<img src="photos/final_case/left_frame.png" width="50%"> 
<br>

### Right Case
<img src="photos/final_case/right_case.png" width="80%">
<img src="photos/final_case/right_base.png" width="50%"> 
<img src="photos/final_case/right_plate.png" width="50%"> 
<img src="photos/final_case/right_frame.png" width="50%"> 
<br>


# Bill of Materials (BOM)

|Item|Name                        |Quantity|Notes                                             |Cost (USD)|
|----|----------------------------|--------|--------------------------------------------------|----------|
|1   |Raspberry Pi Pico           |2       |3pcs because it was the best option               |$4.95     |
|2   |Left PCB from JLCPCB        |1       |                                                  |$13.8     |
|3   |Right PCB from JLCPCB       |1       |                                                  |$13.8     |
|4   |Cherry MX Switches          |55      |70 count, Orange key switch.                      |$8.8      |
|5   |1N4148 Diodes               |55      |100 count                                         |$1.93     |
|6   |M3xD4.6xL3.0 heatset inserts|52      |100 count                                         |$5.18     |
|7   |M3x5mm screws               |7       |50 count                                          |$1.77     |
|8   |M3x14mm screws              |6       |50 count                                          |$2.46     |
|9   |RJ45 Shield Network Jack    |2       |Comes in pack of 2, RJHSE-XM80                    |$3.15     |
|10  |Micro USB to USB-A Cable    |1       |1m                                                |$2.76     |
|11  |USB-A to USB-C adapter      |1       |                                                  |$1.93     |
|12  |Rj45 Connector              |1       |0.5m                                              |$4.05     |
|13  |DSA Blank Custom Keycaps    |62      |85 pcs (any keycaps bigger than 1u counts as 2 pcs|$33.89    |
|14  |                            |        |                                                  |          |
|    |SHIPPING                    |        |                                                  |$17.61    |
|    |TOTAL                       |        |                                                  |$88.49     |

# Credits

This project was possible due to the numerous open-source projects and resources, especially the [the keyther by MagoSaronno](https://github.com/MagoSaronno/keyther/tree/main) as well as many other detailed in the journal. Finally, thank you to Hack Club Keeb for providing the guides and opportunity for me to build a keyboard!
