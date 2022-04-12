# What is the security api?

The security API is a link to the security system so you can make your own programs that run with credentials from the server (If someone has pass, then the code runs etc.) It adds a lot more variability to your creations if you want to add something unique. Want a program that lets you control your robots that only lets you use it if you have a pass? This is the way.

# How to setup the program

check basic example program to show how to set it up

1. Download the program using the wget program on the raw data. Save as securityAPI.lua
2. In your program, include the library using require("securityAPI.lua")
3. Also include the event library with require("event")
4. Have it run the setup method in the security API
5. Make sure a magSwipe event is checked and the 4th variable pulled from it is saved.
6. Have it run the checkPass method passing the 4th variable from step 5 and have 2 variables pulled from that method.
7. Have it check the 1st variable if it's true, then use the second variable as the true false whether you have access or not

that's it. I know it probably doesn't makes sense, so check the basic example program to understand what I'm saying.


# Basic example program
```
local api = require("securityAPI")
local event = require("event")

--[[This sets up the program with the server. If this
is the first time setting up the server, it asks you to
set up the cryptKey and the passes it will check for. Then
it sends the info to the server]]
api.setup()

while true do
  --Check for card swipes
  ev, address, user, str, uuid, data = event.pull("magData") --str is the crypted user information.
  --[[Check the credentials of the user. received checks if it was successful in sending the message.
  If received = true, check will be true or false depending if user has access; If received = false, check is error message
  local received, check = api.checkPass(str)
  if received then
    print("User has access: " .. check)
    os.beep()
    if check then
      os.beep()
    end
  else
    print("Error: " .. check)
  end
end
```