# Update Pinecil V2
1. The easiest way to update the V2 is using the pre-made BLISP executable: there is one for Windows, Linux, and MacOS.
2. Instructions are [here](https://wiki.pine64.org/wiki/Pinecil_Firmware) on the Pinecil wiki page.
3. For Troubleshooting Blisp updates, [see down below](https://github.com/pine64/blisp/wiki/Update-Pinecil-V2#troubleshooting) or [Pinecil Wiki](https://wiki.pine64.org/wiki/Pinecil_Firmware#Troubleshoot_V2_Flashing).
4. If you prefer to build the Blisp Flasher from Code, or have a different need (i.e., ARM architecture), see below.


## Build BLISP Flasher from code

_Note: this has been tested for the BL706 MCU on x86-64. The build process also works on aarch64 and armv7, and Pinebook Pro ARM._

### Linux Steps

1. **Linux set-up**
```
git clone --recursive https://github.com/pine64/blisp.git
cd blisp
mkdir build && cd build
cmake -DBLISP_BUILD_CLI=ON ..
cmake --build .
mkdir tools/blisp/data
mkdir -p tools/blisp/data/bl70x
```
  Note: the blisp command will now be in `build/tools/blisp/` folder and could later be run with flags as ` ./tools/blisp/blisp` unless you cd into that folder.
   
#### Next steps to use the custom build in Linux

⛔ Do not use the Pinecil DC barrel jack while updating firmware or it may destroy the PC and pinecil. ⛔

3. **Get Pinecil V2 firmware** from Github Ralim's IronOS
   
   a. Download the newest stable [firmware release here](https://github.com/Ralim/IronOS/releases) or a beta firmware (go to the bottom of the page, below the Assets section, and get the `Pinecilv2.zip` file).
   
   b. Extract **Pinecilv2.zip** and select a language file (English = `Pinecilv2_EN.bin`).
   
   c. Move the `Pinecilv2_EN.bin` (or selected language) into the same folder as the blisp command.
   
   `build/tools/blisp/Pinecilv2_EN.bin`
   
   d. Could delete the rest of Pinecilv2.zip, it is not needed.

4. Connect Pinecil to PC/laptop: long hold `[-]`, then connect cable. Can release the `[-]` after about 15-20second.
   
   a. V2 screen should be Empty/black,  if not, then repeat connection, or find another cable/port. 

   b. Pinecil connects as a serial port (Linux = /dev/ttyACM_x_, Windows = COM_x_).
  
   c. use `dmesg -w` if you would like to watch the connection, Pinecil BL706 will connect as Manufacturer: BLIOT, ttyACM device.

5. If this fails, see [troubleshooting below](https://github.com/pine64/blisp#troubleshooting).

6. If you are in  the folder  `blisp/build/tools/blisp/`   then execute
```
   sudo ./blisp write -c bl70x --reset Pinecilv2_EN.bin
```

Note: if a different language is selected, replace `Pinecilv2_EN.bin` above with the chosen file name.

7. Almost done: unplug from the PC and restart V2. Hold down the minus `[-]` button to see the new version number.

8. Once the flashing is complete. It is recommended to next go to Advanced > Restore Default Settings [details here](https://github.com/Ralim/IronOS/blob/dev/Documentation/GettingStarted.md#settings-menu).
   Simply go to Advanced settings > Restore default settings, confirm using the `[+]` button. This sets all menu items to defaults, keeps the same firmware version (does not affect any Boot-up logo art if applicable). This is optional, by setting defaults on new firmware first before customizing, it avoids unexpected behavior due to some new changes if you came from a very old version. IronOS usually does not change your custom settings when updating to new releases and usually it's fine.
   
9. Congradulations, enjoy your update and [Stay Fluxey, my friends!](https://www.reddit.com/r/PINE64official/comments/xk9vxu/most_interesting_man_in_the_world_i_dont_always/?utm_source=share&utm_medium=web2x&context=3)

# Troubleshooting
1. If the Pinecil V2 fails to connect to the PC, check the `dmesg` command output.

    a. try different cable: usb-C to C is recommended over Usb-A, especially if you are having issues.
    
    b. don't use a USB hub, directly connect to the USB port on the PC or laptop.
    
    c. try different Usb ports (usb-c recommended). Sometimes the rear ports on a PC are better because they are directly connected to the motherboard.
    
    d. try a different PC/laptop
    
2. It is important to hold down the `[-]` minus button _before_ plugging in the Usb-c cable, and do not release the button for another 15-20 seconds. Try to hold it a little longer before releasing if your computer is slow and it is not working. In rare circumstances on fussy USB ports, keep holding the `[-]` for the entire update.

3. If all of this fails, then join one of the [Live Community Chat channels linked](https://wiki.pine64.org/wiki/Pinecil#Community_links) in the Pinecil Wiki as volunteers there might be able to help.

4. Open a an new issue ticket in this Github/Blisp flasher at https://github.com/pine64/blisp/issues

5. See [Pinecil Wiki](https://wiki.pine64.org/wiki/Pinecil) for hardware information.

6. See [Github Ralim's IronOS](https://ralim.github.io/IronOS/#getting-started) for firmware/software information. This is only the Flasher that loads the firmware; all Pinecil firmware documents and menu instructions are in IronOS.

