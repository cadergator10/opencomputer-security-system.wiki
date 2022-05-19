# Welcome to the opensecurity-scp-security-system wiki!

[If you want video tutorials on this, I will be making them here](https://www.youtube.com/watch?v=Ww2zGUjsZXo&list=PLJjS9EiCaZUUc1ZqsKekK1_S46aFl-682)

Contents:
* nothing here yet
* will add later

# Q&A

***
* Q: Why is there a 2.0.0 and 1.0.0 version of the same thing?
*  A: Compatability reasons. 1.0.0 is the hardcoded version and 2.0.0 is the modular version (meaning that you can add your own passes, variables, and such easily)
***
* Q: I want to change my cryptKey
* A: This has recently been added and can be done in the settings.txt file in the cryptKey area, the dbSettings.txt file in the mineOS .app package folder (or in the dbsettings.txt made by openos database), or in the autoinstaller with the doorcontrols. It is recommended for it to be an array with 5 integers of single digits (ex: {1,2,3,4,5}) THE CRYPTKEY MUST BE THE SAME ON ALL THE DEVICES OR IT WILL CRASH THE SERVER!!!
***
* Q: New autoinstaller says that it can't find a config file
* A: Are you still running the previous 7.0 version of the doorcontrol system? If you are, use the old autoinstaller to wipe files and reinstall with new autoinstaller (recommended) or update the doorcontrol, run it once, and use the autoinstaller again. If you are using the new 1.#.# or 2.#.# system, please file an issue report with exactly what is happening and I'll help.
***
* Q: Multidoor doesn't work after using accelerated door setup without an analyzer component
* A: Try updating the accelerated door setup. The old one had a line of code which entered in the uuid input wrong.
***
* Q: There is something not working quite right and I don't know what is wrong!
* A: File an issue report and explain what's happening, and I'll come and help.
***
* Q: Why aren't there any more Q&A here?
* A: I'll add to it as I get issue reports and questions and such.
***

# Troubleshooting
***
* Autoinstaller feature is not working?
* **It could be a bug with it that I haven't been able to test or find. Please tell me what is happening and I'll try to help as soon as possible.**
***
* OpenOS database isn't working well
* **As I do not work mainly on the openos database, there could be bugs in it I do not know about. OpenOS database also does not support new 2.#.# version, so make sure that's correct too.**
***
* Why does "Entire Door settings" not show up on the diagnostic mode of the diag tablet?
* **Your doorcontrol version may be too old for it. Versions 2.2.1 and up are what I believe to be supported. Before that only gives the main door and passes.**
***
* Why isn't there any more troubleshooting here?
* **Nothing else has come up, and I'll add to here as it pops up. Issue reports help me add more here.**
***

