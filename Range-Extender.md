# What is this?
The range extender is a program you can use to connect a doorcontrol, diagnostic tablet, securityAPI, and autoinstaller to the server from anywhere in a minecraft world! Every rangeextender program has a theoretically infinite limit of linking cards it can control (although limited to three linking cards on a server, since one slot needs a modem.)

# Setup

## Range extender setup

1. build a computer with one modem and the amount of linking cards you need. Any tier screen works and it shouldn't need a ton of memory at all I think. Start it
2. run `wget -f https://raw.githubusercontent.com/cadergator10/opencomputer-security-system/2.4.0/src/extras/rangeextender.lua re.lua`
3. run the program

That should be all to get it up and running. If you add or remove linking cards, make sure to restart the program. Remember: The range extender only works with first party securityAPI, diagnostic tablet, doorcontrol and autoinstallers. If anything is sent through the linking cards to the range extender, it can crash it. Because of the nature of the range extender only really being used to send messages to and from the server, you can use a regular wired modem to connect to the server.

## Device setup

literally plug and play

1. Put a linking card into the doorcontrol, securityAPI, diagnostic tablet, or computer you are going to run the autoinstaller on.
2. Make sure the device ALSO HAS A MODEM! The modem is used for local messages to and from the diagnostic tablet, so it is still very important to have.

That's literally it. The programs will detect the linking card and automatically route all messages going to the server through it. Make sure the linking cards in the rangeextender and this device are linked to eachother, otherwise nothing will be getting received :)