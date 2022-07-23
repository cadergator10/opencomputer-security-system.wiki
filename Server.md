# Overview
The security server is the center of the entire system. It holds all the users as well as doors in it's drive as well as makes the decisions on whether a player is allowed through or not. Essentially the brain. This is the first thing you will install in your world everytime. It also logs all actions and inputs on it's screen, letting you see what is happening.

# Functionality
* You can change the cryptkey of the server in the settings.txt file created. It needs to have five numbers.
* Actions are color coded for easy understanding.

# Logs
There are many functions that are logged in the server.
* updated user list received: An update to the userlist was received. This is caused by the database updating the server after changes are made.
* Received door parameters from id: #: A door was either started, created, or edited and it submitted it's settings to the server.
* Checking if device is linked: this is an extra feature that doesn't have any documentation or programs with it yet, but programs can link to a user uuid to get their username for stuff. Site 91 uses it for ScD testing tablets, so tests go under their username only.
* Checking user...: This is when someone swipes their card. It is checking if they are allowed to go through. What comes after this is whether they are allowed in. It will either say access granted or access denied.

# Installation

2.4.0 Autoinstaller version
1. Turn on the computer and cd to the folder you want to install to
2. Run "pastebin run cP70MhB0"
3. When it comes up, select 1 to say yes to installing the server.
4. After it's done, it will ask if you want to install modules. Go to step 9 if you want to skip this, but it's recommended to at least install sectors.
5. it will download a list of module names and such. For the sake of tutorial reasons we'll install sectors only.
6. Enter the number of the module you want to install
7. The module will be auto installed for you.
8. If you want to install more modules, repeat step 5-6, otherwise enter 0 to exit module installation
9. run server

Old way
1. Turn on the computer and cd to the folder you want to install to
2. run the command wget -f https://raw.githubusercontent.com/cadergator10/opencomputer-security-system/main/src/server/2.%23.%23/server.lua server.lua
3. run server

That is it for installing it. There isn't much you have to do with the server.