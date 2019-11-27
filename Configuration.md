# The global configuration file

The config.cfg file contains important configurations for the overclocking, underclocking and normal processor frequencies as well as for setting how many seconds to wait until the screen turns off and the cpu frequency to assign at that time.

`#OC VALUES`  
`408`  
`702`  
`732`  
`#TIMEOUT`  
`15`  
`#CPU FREQ WHEN SLEEPING`  
`200`

You can change all these values as you wish, but it's best to leave alone the first three frequencies unless you know what you are doing, as the bittboy and pocket go don't accept just any value and may crash if the wrong ones are selected.

OC values and sleep freqquency are not used on the RG-350,

# Screenshots
Screenshots should be inside the different rom folders in a subfolder named "media" and must have the same name as their companion rom but with the "png" extension. So, for "MyGame.nes" you should have "MyGame.png" in the same folder as the rom but under the "media" subfolder.

# Creating a section

Sections are configured in the sections.cfg file inside of the config folder

Each section consists of one line like this one:

> GAME BOY;/mnt/emus/gambatte/;gambatte;/mnt/roms/GB/;.gb,.zip;142;138;153;41;39;140;226;215;210;0;0;0;172;57;107;255;255;255;./resources/gb/logo.png

The different parts of the section are separated by ";" and are, in order:

1) Name of the section
2) Folder where the emulator is located
3) Name of the emulator executable file.
4) Folders where the roms for that section are located, separated by ",". Only one folder in the example but there can be many.
5) Extensions to look for in the rom folder, separated by ",". If you add one, make sure there's no space between the last "," and the "." of the new extension.
6) Colors, in RGB form:
   - The first three numbers are the background color of the header, where the section name is
   - The second three numbers are the RGB values for the text of the header
   - Next are the values for the rom list background
   - Then, the color of the text of the rom list for that section
   - Next ones are the background of the selected text (current rom)
   - Finally, the color of the selected text
7) The final part is the logo that will be shown when pressing A+left or right to switch sections

# Adding a script to the ports section (NOT FOR RG-350)

Scripts are simple ".sh" files placed inside the SCRIPTS folder, used to launch native applications that are not launched through an emulator.

They look like this:

`#!/bin/sh`  
`cd /mnt/apps/calc/`  
`./calc`

You can create your own .sh files based on the existing ones, if you add a new game to your collection, and place them on the SCRIPTS folder, from where they will be picked up in the "ports" section of the launcher.

#Adding a gmenu shortcut to the RG-350
Put any GMenu2x shortcut file inside /home/.simplemenu./scripts and add the ".fgl" extension to it