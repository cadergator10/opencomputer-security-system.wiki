# What is a module?
The 2.4.0 update brings with it the ability to create modules. These modules can be configured however you want and can bring some very VERY interesting functionality beyond the scopes of the regular server and securityAPI's basic functions.

# Building a module
A module MUST have all the default functions and module variables shown in the module prefab. You can remove the settingstable and doortable arrays, however.
## module variables

### Name
It's just the name of the module. It doesn't have a use quite yet, but just set it to the name of your module, I might show it in the history when server is started or something.
### Commands
This is an array of strings. Set it to all the commands you are checking for in module.message. If a command is not set in here, the server will just ignore it completely, so make sure the command is shown.
### skipcrypt
This is an array of strings. Set it to all the commands you are checking for in module.message that aren't encrypted. If a command is left out of skipcrypt that is meant to be in there, then the data will likely come out as a jumbled mess.
### debug
This is the only variable that won't be set by you. This will be setup on module's init by the server. You can create certain functions that won't run unless the debug is set to true, like writing extra lines of data to the server log.

## module.init
This is a function run on the server's first startup. Nothing is passed through it and nothing is returned. Use this to perform an action you want done only on the module's first start up and never again.

## module.setup
This is a function run on the server's first startup and every time the userlist has been updated or the doorslist has been updated. The userlist is passed first and the doorlist second. If anything works on the userlist or doorslist, you can change whatever runs off of it with this function.

## module.message
This is a function run when the server receives a command that is allowed through it (using module.commands array) that doesn't match up with the server's hardcoded commands, so it iterates through all modules installed on the server. It receives a command and the data. You can then check if the command matches up with your required commands and perform functions that way. At the end of the function, if there is no match, you MUST return false.
The return for a successful command match can be VERY complicated, so make sure you understand. you can return SEVEN variables, however some of them can be set to nil:
1. Return true NO MATTER WHAT if there was a match.
2. Set to what you want to print on the server. It takes in a table with tables. Each table in the table must have a text, color, and line variable (line and color is optional) Plus, the server will ignore the first table's line var and always give it a new line. Example: `{{["text"]="Front Text: ",["color"]=0xFF0000,["line"]=false},{{["text"]=" :Back Text",["color"]=0x0000FF,["line"]=false},{["text"]="Bottom Text",["color"]=0x00FF00,["line"]=true}}` Front Text will come first and be red, Back Text comes after Front Text and is blue, and Bottom Text is on a new line and is green.
3. Set to the userlist if you made any changes to it. This will update the userlist on the server as well as update all modules (including yours) using module.setup(). If no changes need to be updated, set to nil.
4. Set to true if you want to send a modem message only to the device which sent it to the server. Set to false if you want to send a modem message to all devices listening to port 199. If no messages need to be sent, set to nil.
5. Set to the first string you want to send over the network. If 5 is nil, you can set this to nil.
6. Set this to the second string you want to send over the network. If 5 is nil or you don't want to send a second value through the modem, you can set this to nil.

### Example Return of a module
return true, "This went well, didn't it?", 0xFF00FF, nil, false, "true", "hello world"