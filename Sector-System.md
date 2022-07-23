# What is it?
The sector system is a system built to make the forceOpen and bypassLock obselete. You can create sectors in the database and configure them to however you like.

# Setup Sector module on Server
This is assuming the server is already setup.

1. Run "pastebin run cP70MhB0" on the server in the directory of the server (not modules)
2. When it detects the old files, select the "Install Modules" function by entering it's number
3. It will install a list of all modules available to autoinstall. Select the Door Sectors module by entering it's number
4. Once it installs, enter 0 to exit module installation
5. Run the server.

The server should now have the sectors module installed.

# Database
The database is where you can change base sector variables, like passes to open/disable lockdowns, etc. You can't change sector status however. Remember: it's recommended to reboot the database to get up to date userlist and sector settings. Also don't leave database on all the time.

## Creating a Sector

1. Turn on Database
2. Press new sector
3. Enter the name you want the sector to be called in the input box
4. Press Add Sector

## Deleting a Sector

1. Turn on Database
2. Press del sector
3. Choose the sector you want to delete
4. press remove sector

## Changing sector variables

1. Turn on Database
2. Select the sector you want to change
3. Set sector's override type to either openDoor or disableLockdown. openDoor just lets you open the door if you have both the correct sector pass and the correct door passes. disableLockdown lets you disable the entire sector lockdown if you have the correct sector pass. disableLockdown works on both lock open and lockdown while openDoor only works on lockdown.
4. Click manage passes to change passes. passes work with the sector's override type to open a door or disable it's lockdown.
5. Choose the pass to add to the sector by choosing the pass from the second dropdown
6. If a group, int, or string pass, set what you want it to check from the input or dropdown below the pass drop.
7. Click add pass to add the pass settings.
8. If you want to delete a pass from the sector, select the pass to remove from the 1st dropdown, then click delete pass.
9. Click the background to leave the menu
10. Click updateserver to update changes.

# Sector Control program

SectorControl is a special program to lockdown or open sectors. It's seperate from all the other programs, so you will need another PC to run it. Recommend at least tier 2 screen and gpu and requires a tier 2 redstone card and ProjectRed bundled redstone. Remember, if any changes are done to Sectors in the Database, you need to restart the sector control program to get changes.

## Installation
1. Set up the computer you are going to be installing this on, and cd, if necessary, to wherever you want to install this.
2. run `wget -f "https://raw.githubusercontent.com/cadergator10/opensecurity-scp-security-system/main/src/extras/sectorcontrol.lua" "sc.lua"` (sc.lua can be changed to another program, but for sakes of tutorial it will be based off of sc.lua)
3. Run sc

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