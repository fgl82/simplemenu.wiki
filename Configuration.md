# The global configuration file

The config.ini file, located in the ~/.simplemenu folder, contains configurations not accessible in the settings screen.

They are  pretty self explanatory, although it's worth pointing out that the numbers seen in the **CONTROLS** section are the ascii key codes.

`[GENERAL]`<br>
`media_folder = media`<br>
`logging_enabled = 0`<br>
`cache = 0`<br>

`[SCREEN]`<br>
`width = 800`<br>
`height = 600`<br>
`hdmi_width = 640`<br>
`hdmi_height = 480`<br>

`[CONTROLS]`<br>
`A = 13`<br>
`B = 32`<br>
`X = 127`<br>
`Y = 8`<br>
`L1 = 280`<br>
`L2 = 278`<br>
`R1 = 281`<br>
`R2 = 279`<br>
`UP = 273`<br>
`DOWN = 274`<br>
`LEFT = 276`<br>
`RIGHT = 275`<br>
`START = 27`<br>
`SELECT = 303`<br>

`[CPU]`<br>
`underclocked_speed = 408`<br>
`normal_speed = 702`<br>
`overclocked_speed = 798`<br>
`sleep_speed = 200`<br>

OC values and sleep frequency are not used on the OpenDingux consoles.

# Section groups
Section groups are a way of grouping, well, sections.
The important things about section groups are:
- On themes that allow it, the name of the section group file will be displayed on screen (so CONSOLES.ini will display CONSOLES when switching groups).
- The names of the sections listed at the top must match with the sections defined below. If we remove a section name from the top list, that section will be hidden


# Sections
. Sections usually mean "a console", so, SNES is a section, NES is also one and so on. There are sections which 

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

Scripts are simple ".sh" files place
***
d inside the SCRIPTS folder, used to launch native applications that are not launched through an emulator.

They look like this:

`#!/bin/sh`  
`cd /mnt/apps/calc/`  
`./calc`

You can create your own .sh files based on the existing ones, if you add a new game to your collection, and place them on the SCRIPTS folder, from where they will be picked up in the "ports" section of the launcher.

#Adding a gmenu shortcut to the RG-350
Put any GMenu2x shortcut file inside /home/.simplemenu./scripts and add the ".fgl" extension to it
***

***
