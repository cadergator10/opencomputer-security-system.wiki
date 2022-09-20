# Quickly get your security system up and running

1. Install the server first by following instructions on Servertine https://github.com/cadergator10/Opencomputers-serpentine
2. Set up the database as well by following instructions on Servertine https://github.com/cadergator10/Opencomputers-serpentine. Install security module using instructions as well (sector module too if you want that as well)
3. Set up the passes (down below)
4. Open up the database at least once and if you want, make a few users.
5. Go to the computer you want to set up the doorcontrol and enter "pastebin run cP70MhB0"
6. Press no for the accelerated door setup (you probably won't be using this yet if you are quick starting your system, its good for huge systems)
7. Enter true for single or false for multi. They are technically the same, except the door's setup is configured to act like a single door.
8. Follow through on the prompts.
9. After you finish, type "ctrl"
10. It should all be set up!

If you have any questions, please report them in the issues area!

## HOW TO SETUP PASSES
1. Press add variable
2. Enter the var name (NO SPACES AND LOWERCASE)
3. Enter the label name (Can have spaces and be capitalized. Looks best being under 10 characters)
4. Choose the type (string is just text, multi-string is like regular string, but multiple strings can be on one pass, level is a number from 0 to 100 i believe and can be exact or be above that number, group is like an int, but every number is labeled which will be edited later, and pass is a true false bool.
5. IF YOU CHOSE STRING OR HIDDEN STRING: You can set it to either be editable, noneditable, or hidden. Editable means you can change it, noneditable means you can only see it, and hidden doesn't let you see what is set in people's accounts.
6. IF YOU CHOSE LEVEL: if check above is toggled, it will check for that level and above, but if not toggled, it will check exactly that (x>=3 vs x=3)
7. IF YOU CHOSE GROUP: this is where you add the group names. They can have spaces, but every group is seperated by a comma. ENTER IN THIS FORMAT! "group 1,group 8,group 3,group 4" No spaces before or after comma.
9. Press add var. Changes will be applied to every user.

## HOW TO DELETE PASSES
1. press remove var
2. choose from the dropdown the var you want to delete
3. press remove var. Changes will be applied.

## HOW TO EDIT PASSES
1. press edit var
2. choose from the dropdown the var you want to edit (Everything but bool passes can be edited)
3. change the settings you want. Level/int passes allow you to change the check above value, string and multi-string passes let you change it from editable to uneditable to hidden, and group/-int passes let you change the groups.
4. Press change var. All changes should be applied.