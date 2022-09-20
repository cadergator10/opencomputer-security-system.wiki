# What is it?
The sector system is a system built to make the forceOpen and bypassLock obselete. You can create sectors in the database and configure them to however you like.

# Installation

The way you install this is to ensure you install the Sector module along with the security module in the database, which will install the modules on the server and database.

## Creating a Sector

1. Turn on Database
2. Press new sector
3. Select the sector that was added
4. Change the name in the text box next to that list.
5. The name should be changed.

## Deleting a Sector

1. Turn on Database
2. Select the sector you want to remove
3. Press del sector
4. The sector should be removed.

## Adding a sector variable
1. Select the sector you want to add the pass
2. Choose the pass you want to add
3. Change the extra data associated with the pass that is necessary. If level (int) pass, enter the level you want to check for. If group (-int) pass, then select the group you want to check for. If multi string or regular string, enter the text you want to check for. If bool, nothing is needed.
4. Choose the lock bypass type. If disableLockdown then it will disable any lockdown active with a double swipe. If open Door then, if a sector is in lockdown, it will let you enter anyway.
5. Choose priority. 1 is highest priority and 5 is lowest. The pass set to higher priority will be enacted on than one with lower priority if someone has both passes.
6. Click add pass. This will add the pass to the list in sectors.

## Removing a sector variable
1. Select the sector you want to remove the pass from
2. Select the pass you want to remove
3. Press remove pass. The pass will be removed from the list.

## Editing a sector variable
1. Select the sector you want to edit a pass for.
2. Select the pass you want to edit.
3. Press edit pass. It will copy all variables over to the data area on the right of the list and remove it from the list.

# Sector Control program

SectorControl is a special program to lockdown or open sectors. It's seperate from all the other programs, so you will need another PC to run it. Recommend at least tier 2 screen and gpu and requires a tier 2 redstone card and ProjectRed bundled redstone.

## Installation
1. Set up the computer you are going to be installing this on, and cd, if necessary, to wherever you want to install this.
2. run `wget -f "https://raw.githubusercontent.com/cadergator10/opensecurity-scp-security-system/main/src/extras/sectorcontrol.lua" "sc.lua"` (sc.lua can be changed to another program, but for sakes of tutorial it will be based off of sc.lua)
3. Run sc
4. If the port is not shown on the server, it will ask you for the port. Enter the port the server is set to (default is 1000)

## Redstone Setup
1. Use the arrow keys to select which function you want to change. Down/Up selects one of them from the current page, while Left/Right changes the page.
2. Press Enter to select the function
3. Enter the side you want to check the redstone for. You can either type it out or enter the list num from the opencomputers sides API
4. Enter the color you want to check the redstone for. You can either type it out or enter the list num from the opencomputers colors API.
5. After this is done, it should be set to that color and side if done correctly. Plus, if any other functions are set to the same thing, it will reset that function to nothing again, meaning no overlapping.

## Using it.
1. Change the redstone power going into one of the sides of the computer to either on or off, depending on whether you want it locked or not.
2. When the configuration of the sectors is how you want it, you can submit it to the server and all doors by powering the color and side setup to the Update the Server function
3. Sectors should be sent to the server and doors changed.