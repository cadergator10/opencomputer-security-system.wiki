# What is it?
Diagnostics is the program you can put on a tablet which has certain very helpful features you can use. Currently, it has the diagnostics, accelerated door setup, runtime door editing, and remote control programs on it. Requires a tier 2 graphics card.

## Diagnostics
This is how you can see what all the doors are set up to, check passes, and see if the door is working correctly.

### Instructions
1. Turn on the tablet and run the program
2. Press 1 to select diagnostics
3. Swipe the door's magreader you want to check

That's it. There are 3 pages: main door, pass types, and entire door. Entire door only shows up if its a multidoor and lets you see all the door configurations. main door shows the specific door you swiped. pass types shows all the pass configurations for the door.

## Accelerated Door Setup
Accelerated door setup is a much easier and quicker way to set up doors, especially multi doors. It involves you requesting to use the accelerated door setup on the autoinstaller, then entering the code onto the tablet that shows up on the doorcontrol screen. This will link them together so you can do all the editing on the tablet. On top of that, if you build the tablet with an analyzer component in it, you can scan the door controller and the magnetic card reader INSTEAD of copying the uuid and pasting it. It speeds up setup considerably.

### Instructions
1. Turn on the tablet and run this program
2. press 2 to select accelerated door setup
3. Run the autoinstaller on the door control and select the option to use the accelerated door setup.
4. enter the 4 digit code from the door control onto the tablet.
5. You should be linked now, and able to do all autoinstaller functions on the tablet.

To scan the blocks with the tablet (when prompted), hold right click for a second. DO NOT SNEAK RIGHT CLICK as this will reboot the tablet, unlinking the tablet and breaking setup (meaning a restart of setup is necessary)

## Runtime door editing
Sometimes, it's much easier to edit the door without having to close out of the program and enter the pastebin code everytime. What this does is it will allow you to swipe the admin card in the door control system and edit it straight from the tablet. Then, when your done, it submits it to the door control, which then sends it to the server. You can edit the door type, name, toggle and delay, passes, uuids for reader and door control, and sector (forceopen and bypasslock obselete as of 2.4.0, but editing prior versions still works) Notice: uuid editing does not support scanning the reader and doorcontrol, so you will have to click them with an analyzer and copy the uuid that way.

### Instructions
1. Turn on the tablet and run this program
2. press 3 to select runtime door editing
3. Swipe the admin card on the doorcontrol you want to edit
4. The diag info as well as labels on what to press to edit parts of it should appear on the tablet.

There should be a space below all the diag info. This is where all the text will be when editing the door. This means you should be able to see all previous variables while editing for reference (if needed)

### Controls:
+ Left and right arrows: changes the page (if a multidoor with more doors.) Will be disabled if editing a door.
+ Enter: Identify the door you are changing. This is helpful if you have a big multidoor system. If using the new OpenSecurity version (currently not pulled into the main branch yet), it will flash the magreader lights for a few seconds. If using earlier versions, it will open and shut the door a few times. Only works for multi doors.
+ Clicking the screen: Will finish editing and submit the data to the door controls. Disabled if editing a door.
+ Number keys: Will select what you want to edit. They will be listed on the tablet as to which they edit.

## Remote Control
This program allows you to open or toggle doors from any distance easily without being there with a valid card. This can be useful if you need a door to be locked open for something or want to open it however long you set it to.

### Instructions
1. Turn on the tablet and run this program
2. press 4 to select Remote Control
3. It should pull all the doors from the server and sort them into pages of 9 doors.
4. choose the door you want by changing the pages until you see the one you want and selecting it with the number keys.
5. Make your opening selection. 1 just toggles the door, either to open or close it. 2-4 open the door by 5, 10, or 30 seconds. 5 lets you set the delay of the door.

###Controls:
+ Left and right arrows: changes the page (if there are more than 9 doors part of the security system)
+ Clicking the screen: Will exit the program if on main list page or leave the selected door if you have one selected.
+ Number keys: Makes selections on the screen, either selecting which door you want or choosing one of the door opening options.