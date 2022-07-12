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
1. Turn on the computer and cd to the folder you want to install to
2. run the command wget -f https://raw.githubusercontent.com/cadergator10/opencomputer-security-system/main/src/server/2.%23.%23/server.lua server.lua
3. run server

That is it for installing it. There isn't much you have to do with the server.