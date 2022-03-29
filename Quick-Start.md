# Quickly get your security system up and running

1. You should first install the server onto your computer. This should have a lot of ram if you can (2 3.5 best, 4 3.5 recommended) and at minimum tier 2 screen but 3 is best. Choose the 1.#.# system if you don't care about pass setup or the 2.#.# system if you want to add your passes and variables and such. SERVER MUST BE DONE BEFORE DOORCONTROL SYSTEMS CAN BE SET UP
2. Set up the database. If you have the 1.#.# system, you can install the openos or mineos versions, but if it's 2.#.#, there is only a mineos system. If doing openOS, wget the raw files for both the gui.lua and database lua into the same folder on the computer. gui.lua must be named as such, but the database can be named anything. If doing the MineOS database (recommended), install MineOS on the computer, and then open the appstore and search up "security database" and choose the correct one based upon your server choice (1.0 or 2.0).
3. IF USING SERVER VERSION 2.#.#, SCROLL DOWN TO BOTTOM FOR HOW TO SET UP PASSES! THIS SHOULD BE DONE BEFORE SETTING UP ALL DOOR CONTROLS!!!
4. Open up the database at least once and if you want, make a few users.
5. Go to the computer you want to set up the doorcontrol and enter "pastebin run cP70MhB0"
6. Press no for the accelerated door setup (you probably won't be using this yet if you are quick starting your system, its good for huge multidoor systems)
7. Choose multi or single, making sure to follow the prompts exactly, as a misstype could crash the computer.
8. Follow through on the prompts. If you get to forceOpen and bypassLock, just enter the default. It won't do anything to your system.
9. After you finish, type "ctrl"
10. It should all be set up!

If you have any questions, please report them in the issues area!

HOW TO SETUP PASSES
1. Press add variable
2. Enter the var name (NO SPACES AND LOWERCASE)
3. Enter the label name (Can have spaces and be capitalized. Looks best being under 10 characters)
4. Choose the type (string is just text, hidden string is one you can't edit from the database, level is a number from 0 to 100 i believe and can be exact or be above that number, group is like an int, but every number is labeled which will be edited later, and pass is a true false bool.
5. IF YOU CHOSE LEVEL: if check above is toggled, it will check for that level and above, but if not toggled, it will check exactly that (x>=3 vs x=3)
6. IF YOU CHOSE GROUP: this is where you add the group names. They can have spaces, but every group is seperated by a comma. ENTER IN THIS FORMAT! "group 1,group 2,group 3,group 4" No spaces before or after comma.
7. Press add var. Now it will say to restart the database. After you do this, all changes will be applied and added to every user.

HOW TO DELETE PASSES
1. press remove var
2. choose from the dropdown the var you want to delete
3. press remove var. Now it will say to restart the database. After you do this, all changes will be applied and added to every user.
Please note: All door versions before 2.1.1 will be broken if a pass is deleted. Door versions 2.1.2 and after will be fine, but if a pass was set for a door, the door will not open, but should not crash.

There is no ability to edit passes. If you want to add a group or you make a mistake, you must delete the var and add it again.