---
title: "Custom Keyboard"
github: "https://github.com/jijiaceness/custom-keyboard"
description: "A fully custom 55-key split mechanical keyboard built from scratch, featuring ortholinear keys and an RJ45 socket that supports hot-plugging"
created_at: "2026-08-10"
total_time: "40h 30m"
---

# August 10, 2026: Brainstorming my keyboard
<!-- fabricate:entry 1270 -->

I first planned my layout for my approximately 60% split keyboard with two Raspberry Pi Picos. I was inspired by keyboards I saw online and wanted to include a trackball and an OLED screen, but later I gave up on the idea as I was a beginner who was already overwhelmed by this project.
I experimented with two different thumb clusters and decided eventually on the row shown in the left sketch.

| | |
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/3640a67763878efec31c59fc0b19fb74c1dea21dffdcdee77ebc97cdd7842457/image-jpeg/first_keeb_sketch.jpeg" style="width: 90%; transform:rotate(90);"> | <img src="https://fabricate.hackclub-assets.com/97cca5988e0e9c6deb2205a0e800ca692a08e03c4ecf57c2f057b35d9330d932/image-jpeg/second_keeb_sketch.jpeg"> |



---

**Total time spent: 1h**

# August 10, 2026 (entry 2): Making the schematic
<!-- fabricate:entry 1271 -->

This took such a long time for something that is pretty simple. I was completely new to KiCad and didn't get the workflow from schematic to PCB editor, which came back 
to bite later. I thought that I had to arrange the switches and diodes in the schematic according to the physical layout of my keys. After finally watching a tutorial, I managed
to finish the schematic and route it the Pico. 

A big mistake I made was putting the left and right sides of my keyboard in the same project.
I thought I could use mouse bites to merge them into one PCB, but that ended in failure and I spent a very long time after trying to move the right keyboard into another project
(I had to redo the whole right side basically).

<img src="https://fabricate.hackclub-assets.com/97a3d4bd88d4ed55dd4cf24381b37864ac668f06d8e8ceabe7cde91f0f2ea115/image-png/left_side_schematic.png">
<img src="https://fabricate.hackclub-assets.com/c4baa8b2d7e78326a0eaa52373f4daf634030274a552c77adb36df3a9d879b8e/image-png/right_side_schematic.png">

This is not the final version of the schematic. I had to make a few changes when it came to putting the RJ45 socket.


---

**Total time spent: 3h**

# August 15, 2026: Creating the configuration in the PCB Editor
<!-- fabricate:entry 1272 -->

Even though I struggled a lot with the schematic, making the PCB itself turned out to be much harder.

I first arranged the switches into my desired layout, but the switches weren't aligning perfectly with just Shift+M, and it took me a couple of Google Searches to discover Shift+G.
Even then, it was still difficult to get the perfect spacing since I had to rotate the column of switches first and then move them next the previous column, and Shift+G didn't really help with that since once rotated, the switches didn't align with the grid.

<img src="https://fabricate.hackclub-assets.com/9f984a382dd1f5835289e1e26884ff3cc49bea3ee03ed0fae2ee2afeb792898c/image-png/screenshot%20for%20keeb%20--%20kicad%20keyboard%20layout.png">
<br>

I put the diodes next to the switches (Shift+G was very useful for this) as well as the Raspberry Pi Pico.

<img src="https://fabricate.hackclub-assets.com/b09f959058de84bd801fb36e89ef6f2bd70ca7ae7021ff0250bffc7db6e9d356/image-png/keeb%20-%20added%20diodes.png">
<br>


---

**Total time spent: 2h**

# August 15, 2026 (entry 2): Adding the edge cut and mousebite
<!-- fabricate:entry 1273 -->

The process for the edge cuts was painstakingly long because of my key layout. I experimented with different shapes but eventually just decided to follow the shape of the switches.
Also, I know now that the Raspberry Pi Pico position is wrong, I later fixed it so the pink USB Cable area was outside the edge cut.

<img src="https://fabricate.hackclub-assets.com/ae031a90fb624a11e96a425300a4bcf4b04b816e120cad112d6ba088e03f0cb0/image-png/kicad_edge_cut.png">
<br>

I added mouse bites to connect the sides, which ended up causing a lot of errors and not being used in the final version.

<img src="https://fabricate.hackclub-assets.com/fb1e1c2f2b9502b7d1cd2340b2fef7c3fd4fb5256d0fed8a7a02b904d7124033/image-png/keeb%20-%20added%20mousebites.png">
<br>


---

**Total time spent: 1h 30m**

# August 16, 2026: Routing and ground filling
<!-- fabricate:entry 1274 -->

Routing was surprisingly fun and satisfying to do, even though I had to redo all of them later after deciding to use the RJ45.

<img src="https://fabricate.hackclub-assets.com/85cc94e66821f149b64ebac35a573e2d50412e555abbbcb47722254664d889b6/image-png/keeb%20-%20finished%20routing%20both%20parts.png"> 
<br>

Ground filling was pretty tedious because I had to match the border to my complicated edge cut.

<img src="https://fabricate.hackclub-assets.com/cf9dd641a37ab98875bf6c1bf1b82a474f4c88863aa2cb8a01c19df4e0c3db64/image-png/keeb%20-%20ground%20filling.png">

I'm not sure if this was just an issue I was too inexperienced to fix, but I couldn't ground fill with the schematic symbol that the Keeb docs recommended because not all the GPIO pins were shown. I tried to modify the symbol, but eventually I just found a new symbol off of Github that had all the pins.

<img src="https://fabricate.hackclub-assets.com/f7b972a612cf6bff1877bbd33677fe44ba6551083c50699ceeca1373b06d0cd1/image-png/new%20Pico%20symbol.png" width="30%">
<br>


---

**Total time spent: 3h**

# August 23, 2026: Fixing the many errors from DRC
<!-- fabricate:entry 3194 -->

When I ran the DRC, I had so many errors (186 to be exact) and many more warnings (I'm sorry I forgot to take a screenshot).
It took many KiCad forum and Reddit rabbitholes to fix these errors (thermal spokes, Gnd zones, unconnected tracks).

The achievement I'm most proud of in this whole project: having no errors!
(warnings were all related to silkscreen due to positioning of Pico and mounting holes, which I didn't want to move)
|Left DRC|Right DRC|
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/d20ef2b3f7ebd85a96bb461efdb444c654fbba11f10c216c1396992ce72ff7de/image-png/left%20DRC.png"> | <img src="https://fabricate.hackclub-assets.com/e1288264ca82fa2199d4971709310907742da381a750a41122a249cbc1c4f415/image-png/right%20DRC.png"> |

This was also the time I realized my big mistake of not making two separate projects for the left and right PCBs.
I had to make many backup versions and restart KiCad a lot to somehow separate the two PCBs without losing all my progress.
Unfortunately, when I redid my schematic editor and updated my PCB in the PCB editor, the whole layout was lost and I basically had to redo it.


---

**Total time spent: 4h**

# September 6, 2026: Connecting the PCBs
<!-- fabricate:entry 1275 -->

Most split keyboards used a TRRS cable to connect the two sides, and I was going to use that too until I discovered that if you unplugged a TRRS cable accidentally while the keyboard is connected to the computer (hot plugging), you could severely damage the microcontroller.
Knowing me, I would definitely accidentally unplug the cable, so I opted for an RJ45 even though it made my 3D case a big uglier.

It took me a while to figure out how to route the RJ45, and because specific GPIO pins supported Tx and Rx, I had to move some of my columns and rows around in the schematic, resulting in having to redo all the routing.

|left RJ45|right RJ45|
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/7afc78973ad2d2af7967cb441274d41051fea7d318d50313974a1aac719dfce2/image-png/left%20RJ45%20socket%20layout.png"> | <img src="https://fabricate.hackclub-assets.com/d586bda399949194fa6affa63670a37c258e66e28f5ba0d7ecd9ab3c94313e50/image-png/right%20RJ45%20layout.png"> |
<br>
I wanted to thank and credit MagoSaronno (https://github.com/MagoSaronno) who made the Keyther (https://github.com/MagoSaronno/keyther). It was really helpful seeing a public project that used the same socket, RJ45, that I wanted to use.

### Final version of schematics:
<img src="https://fabricate.hackclub-assets.com/3f83a443f89e8567419f2ef43a5bf20947612ed7bc6908b8e2eb305cbdbadc74/image-png/final%20left%20schematic.png" width="80%">
<img src="https://fabricate.hackclub-assets.com/3cf56c2db65d3d28434483d488420f741095aaaf484f4de0522bd14626390873/image-png/final%20right%20schematic.png" width="80%">

### Final versions of PCB:
<img src="https://fabricate.hackclub-assets.com/5b4c429a6eb5787f4fbf9744ecd43d5f7b5bb4e9cb1f5b318b9459f84ddf64ba/image-png/revised_left_pcb.png" width="80%">
<img src="https://fabricate.hackclub-assets.com/194fef0e76ed34d4b8cce8dbf265c3ffc791d08a2c06105f1881089e95f19829/image-png/revised_right_pcb.png" width="80%">

### 3D view of PCB:
|left view|right view|
| --- | --- | 
| <img src="https://fabricate.hackclub-assets.com/8159f3645ec46b2d45b53d49184a1b7d006bde259200d50b716b0a40afcebcd5/image-png/kicad%20left%203D%20viewer%20front.png"> <img src="https://fabricate.hackclub-assets.com/68e66f55f6f72c21b0a4ae02cafe9507a71fd60723cd5910a06d5930c255598c/image-png/kicad%20left%203D%20viewer%20side%20view.png">| <img src="https://fabricate.hackclub-assets.com/29d785fc9683d4fdce2f33a6b35b0b06dd87495308fda571213eaae16ff57737/image-png/kicad%20right%203D%20viewer%20front.png"> <img src="https://fabricate.hackclub-assets.com/1fe1588fa60c9106ab34d40c5da936f6ffa9132614d8b8eeb1e17b23f761a381/image-png/kicad%20right%203D%20viewer%20side%20view.png">|



---

**Total time spent: 3h 30m**

# September 10, 2026: Starting the right 3D case
<!-- fabricate:entry 1276 -->

It took a while for me to get used to Onshape's interface as I was completely new to CAD.
My sketches at the beginning were a mess and I had to redo them many times. Here is my final sketch, which still looks pretty complicated because of the complex shape.
<img src="https://fabricate.hackclub-assets.com/62e38f998247a3cdfb22bede1695656e32c462b2bb97cbd7e0d009daf7227abd/image-png/right%20base%20sketch.png" width="70%">
<br>

I also had issues with importing my PCB and the attached 3D models because there were too many parts. I had to manually delete most of the parts so Onshape wouldn't take a minute to load every edit I made.
<img src="https://fabricate.hackclub-assets.com/1ff1d8366202570bb93f9000de30b9dca442c0dd08f902a95d7e6c276bffb555/image-png/right%20PCB%20model%20onshape.png" width="70%">
<br>


---

**Total time spent: 3h**

# September 12, 2026: Making the case and plate
<!-- fabricate:entry 1277 -->

I extruded my sketches and made the top plate. I didn't include the RJ45 socket in the creation of the top plate because I wasn't sure what I wanted the final case to look like with the socket as it was quite bulky.

The right case with the base and plate done:
<img src="https://fabricate.hackclub-assets.com/a2b0ec3e67ef7e19a41e1a32256b4f1535e5eb550968700cc12fac9a39f1f7c1/image-png/right_side_with_top_plate.png">
<br>


---

**Total time spent: 2h 30m**

# September 18, 2026: Starting the left 3D case
<!-- fabricate:entry 1278 -->

The left side was so much easier because I had ironed out all of the difficult parts when developing the right case. I was also much more experienced with using Onshape, and that sped up the process even more.
|base sketch|PCB after deleting parts|
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/d0f8db60dc3e96101e9c2bb03fda08ebf6ef50378bd4ae3f6e43ba773d0bb765/image-png/left%20base%20sketch.png"> | <img src="https://fabricate.hackclub-assets.com/cc7b3d1c84088fc618bd46b44cd6409792cd8dfa925cb0d64978eac4efe13d1f/image-png/left%20PCB%20model%20onshape.png"> |
<br>

I realized that in order for my keyboard to connect to each other, all the space around the RJ45 had to be open, so I removed parts on all my case layers. That way the ethernet cable will actually be able to plug in. 

The left case with the base and plate done:
<img src="https://fabricate.hackclub-assets.com/173ead558d747e5807072377acf49cc30549d0931bb159e27f257b924b1e2339/image-png/left_model_in_progress.png">
<br>


---

**Total time spent: 3h**

# September 25, 2026: Outlining firmware functionality
<!-- fabricate:entry 1280 -->

Planning the layers I wanted for my keyboard was pretty fun. I was pretty ambitious in what I wanted my keyboard to be capable of so hopefully they will be useful when I flash my PCB and actually make use of the layers.

<img src="photos/layers_sketch.jpeg" width="60%">
<br>


---

**Total time spent: 30m**

# September 25, 2026 (entry 2): Writing the Firmware in QMK
<!-- fabricate:entry 1281 -->

I thought this section might take a long time as well, but surprisingly, I finished writing the firmware pretty quickly. I'll definitely have to troubleshoot it when I actually get my board, but I do at least have a base to start with.

The most difficult part of writing the firmware was integrating QMK into VSCode. For some reason, the keymaps.c file kept giving errors when they weren't supposed to because VSCode didn't recognize the syntax. Somehow, I managed to get my files to work, I'm honestly still not sure what exactly was the problem. I think the extensions I installed for QMK might've been clashing with VSCodes's native syntax checker.

<img src="https://fabricate.hackclub-assets.com/03ce49a911173d2caf8da11558e1aea0df2392be3bedc90676337a4d763d6004/image-png/QMK%20working%20files.png" width="30%">
<br>

Anyways, I made my project under the Lily58 directory because their keyboard seemed the most similar to mine. They used a json instead of a c file for their keymap however, so I had to look up some tutorials and other keyboards to write mine in C. This guide (https://vikasraj.dev/blog/qmk-pi-pico-rp2040) and the QMK docs were also extremely helpful for coding the connection between split keyboards with RP2040. I spent a lot of time reading the docs to understand how the info.json, layouts.h, and keymaps worked in relation to each other.

Info.json

<img src="https://fabricate.hackclub-assets.com/e72ad41fffb2774db26dc538bb3e696fdf09d8adc85e09f4bc2ade5b77589173/image-png/info.json_in_progress.png" width="70%">
<br>

keyboard.h

<img src="https://fabricate.hackclub-assets.com/d8bfe7609d179049e03a9269cab12951e0349a242c5c3b157d6c6b959efdf792/image-png/keyboard.h_in_progress.png" width="70%">
<br>

Making the keymaps:

<img src="https://fabricate.hackclub-assets.com/0802316bb528b7547efb36d2f3334a97bef0038e4ebec3e218026dcc9a56383c/image-png/keymaps_in_progress.png" width="70%">



---

**Total time spent: 4h**

# September 27, 2026: Finalizing for Submission
<!-- fabricate:entry 1282 -->

I made the BOM and README all at once since I was in a bit of a time crunch (the program ends very soon at the time I'm writing this).

<img src="https://fabricate.hackclub-assets.com/17c4184516e728442fe13d7e6c96d4c9d86af939fb45e88c15c628d1d49d4b7c/image-png/BOM_sheet.png" width="60%">
<br>

**Finally submitted!!**

<img src="https://fabricate.hackclub-assets.com/9cc30d5fc65fad8ef8a58e265306b4e3d9f0f0141d840fc33f7f02d2f55a28d5/image-png/submission_screenshot.png" width="40%">


---

**Total time spent: 3h**

# November 16, 2026: Changing Heat-set and Screw Holes in Case
<!-- fabricate:entry 3179 -->

This entry is quite a bit later than my previous one because my project was moved to Fabricate and I was really busy with Atlantis, an 8-week CAD program.
I realized that the screw holes in my case were created wrong; they were too small for the heat-set inserts and M3 screws I was planning to use and there was not enough room around them. As a result, I increased the heat-set holes to 4.6mm and adjusted plate dimensions to accommodate for the extra width. I then did the same for the other side.

|||
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/f317836e8ebb61bb2acf2a81c1a2c5a56f90db750b1d8eff52e630318015f8ec/image-png/heatset_sk_base.png"> | <img src="https://fabricate.hackclub-assets.com/df65a86da01ab8656554cb10c2da4d1d6c9db6846ef4979b6980e0325a055cfd/image-png/heatset_sk_plate.png"> |
<br>


---

**Total time spent: 2h**

# November 20, 2026: Making Left Keyboard Case Assembly
<!-- fabricate:entry 3563 -->

Today, I made the assembly for my left keyboard case after my keyboard was returned in Fabricate. I was having issues with Onshape lagging previously with my pcb, but I changed my switch model to a simpler one, and I had very few issues.

<img src="https://fabricate.hackclub-assets.com/db572cc9b4d12827ba489a28ac6b8233d1862007f073662576c289e53f85c9b0/image-png/simplified_switch_model.png">
<br>

I spent a lot of time looking for 3D models of heat set inserts and screws in the dimensions I wanted. I ended up having to alter them a bit in Onshape to get them in the right size, like changing the outer diameter of the heat set insert to 4.6 mm and the M3 screw to 14mm.
<br>

|||
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/006a9a9e435e8431cc78ce71c6f63f32551e7bba4f207cbbf414634ed536f5f6/image-png/left_base_screws.png"> | <img src="https://fabricate.hackclub-assets.com/bdc7fb3d41efe87e79fb599e4fad9ba7ef1116e1b5581dbb3293671ade51de8d/image-png/left_plate_screws.png"> |
<br>


---

**Total time spent: 3h 30m**

# November 20, 2026 (entry 2): Making Right Keyboard Case Assembly
<!-- fabricate:entry 3568 -->

I made the right case assembly after importing the new right pcb. I finished it a lot quicker because there were less technical difficulties and I could use the heat set inserts and screws from the left keyboard part studios.
<br>

|||
| --- | --- |
| <img src="https://fabricate.hackclub-assets.com/2d09a74ecd76c5a05362a41d2d1024246693f9830a7486f44fdc7ab998b0da6f/image-png/right_screws_base.png"> | <img src="https://fabricate.hackclub-assets.com/20dd88c21b56bc76b7b2d720ee0062bb92e4031b9d9c25974f7a4518b843a01d/image-png/right_screws_plate.png"> |
<br>


---

**Total time spent: 30m**

# December 4, 2026: Updated BOM
<!-- fabricate:entry 4693 -->

I edited the BOM as well as the BOM table in my README to reflect the prices from a deal I had in AliExpress because I forgot to add a screenshot to my previous submission. It ended up being a lot cheaper than I expected, which I was happy about.

![](https://fabricate.hackclub-assets.com/22358c3767217eb27f8012de45686aa270313a4accbabd4ab9d18065d26efbb9/image-png/Screenshot%202026-12-04%20at%203.47.52%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/827a8103ca5368d65162887a0d73d9f20de3e70603215460c4ab8f08eea14add/image-png/Screenshot%202026-12-04%20at%203.48.25%E2%80%AFPM.png)

**Total time spent: 30m**
