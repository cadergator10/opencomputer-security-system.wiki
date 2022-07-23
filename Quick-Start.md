# Quickly get your security system up and running

1. You should first install the server onto your computer. Run "pastebin run cP70MhB0"
2. When it comes up, select 1 to say yes to installing the server.
3. After it's done, it will ask if you want to install modules. Go to step 8 if you want to skip this, but it's recommended to at least install sectors.
4. it will download a list of module names and such. For the sake of tutorial reasons we'll install sectors only.
5. Enter the number of the module you want to install
6. The module will be auto installed for you.
7. If you want to install more modules, repeat step 5-6, otherwise enter 0 to exit module installation
8. The server should now be installed. Start the Server
9. Set up the database. Install MineOS on the computer, and then open the appstore and search up "security database" and choose the correct one (2.0 version).
10. Set up the passes (down below)
11. Open up the database at least once and if you want, make a few users.
12. Go to the computer you want to set up the doorcontrol and enter "pastebin run cP70MhB0"
13. Press no for the accelerated door setup (you probably won't be using this yet if you are quick starting your system, its good for huge multidoor systems)
14. Choose multi or single, making sure to follow the prompts exactly, as a misstype could crash the computer.
15. Follow through on the prompts.
16. After you finish, type "ctrl"
17. It should all be set up!

If you have any questions, please report them in the issues area!

## HOW TO SETUP PASSES
1. Press add variable
2. Enter the var name (NO SPACES AND LOWERCASE)
3. Enter the label name (Can have spaces and be capitalized. Looks best being under 10 characters)
4. Choose the type (string is just text, hidden string is one you can't edit from the database, level is a number from 0 to 100 i believe and can be exact or be above that number, group is like an int, but every number is labeled which will be edited later, and pass is a true false bool.
5. IF YOU CHOSE LEVEL: if check above is toggled, it will check for that level and above, but if not toggled, it will check exactly that (x>=3 vs x=3)
6. IF YOU CHOSE GROUP: this is where you add the group names. They can have spaces, but every group is seperated by a comma. ENTER IN THIS FORMAT! "group 1,group 2,group 3,group 4" No spaces before or after comma.
7. Press add var. Now it will say to restart the database. After you do this, all changes will be applied and added to every user.

## HOW TO DELETE PASSES
1. press remove var
2. choose from the dropdown the var you want to delete
3. press remove var. Now it will say to restart the database. After you do this, all changes will be applied and added to every user.
Please note: All door versions before 2.1.1 will be broken if a pass is deleted. Door versions 2.1.2 and after will be fine, but if a pass was set for a door, the door will not open, but should not crash.

## HOW TO EDIT PASSES
1. press edit var
2. choose from the dropdown the var you want to edit (only int and -int, or level and group vars, can be edited)
3. change the settings you want. Level/int passes allow you to change the check above value, and group/-int passes let you change the groups.
4. Press change var. It should restart the database. After you do this, all changes will be applied.