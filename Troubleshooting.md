**I only see the Scripts/Ports section**  
Open sections.cfg  
Check your rom paths, make sure they are pointing to your roms and have a "/" at the end  
Check that the extension of your roms is listed in the section config (for instance, snes might have .smc but you may have .sfc roms)

**I have changed the extension but my roms still don't show up**  
Make sur e you are not putting spaces between commas (".sfc.smc", good, ".smc, .sfc", bad)

**I only see a black screen when launching SimpleMenu**  
All your rom paths seem to be wrong or, alternatively, you don't have roms.  
You may also have deleted the scripts/ports and favorites section.
Check rom paths and stop fiddling with the sections.cfg so damn much!!! :P

**I see my roms but, when launching them, nothing happens and I get sent back to the menu**  
Check that both your emulator folder for that section as well as the name of the emulator executable are correct in sections.cfg

**MAME doesn't launch my roms after picking them in SimpleMenu**  
If you are using MAME4All, it won't accept roms as command line parameter and forces you to use its own rom picker
If Using XMAME, you just need to put an * before the section name.


