# Basic Information

The new multipass system is a more advanced version of pass checking. While before, it involved having one door being set to one pass, now you can set one door to have a variety of functions! Note: This is for the new 2.2.0 version of everything (not out as of when I am making this wiki), so if you have a version prior to this or a 1.#.# door, this is not applicable.
When you do update a door to the 2.2.0 version, it will automatically change the config to fit the new version (meaning no resetting up doors!)

# Pass Types

There are four pass types.
Supreme -> this is kind of like a staff pass (except staff will let you through no matter what). If you have this, you are allowed through the door no matter what other passes you don't have or what passes are rejected.
Reject -> If someone has this pass, they are not let in at all no matter if they have another pass allowing them to (unless they have a supreme pass or staff)
Base -> This is like a supreme pass, except if someone has a reject pass, then all base passes are void. They also have the ability to be linked up to "add" passes, meaning you can require both a certain level and a pass!
Add -> This is a pass that can be linked to by base passes. They will not be checked at all unless a base pass is linked to them (remember that multiple base passes can use the same add pass, and not each add pass has to be linked to every base pass)

# Autoinstaller setup

It can seem tedious to set up, but when you get to the part to set up the passes, here is how to do it.
<ol>
<li>Enter amount of add, base, reject, and supreme passes you want</li>
<li>Fill out the info for each add pass</li>
<li>Fill out the info for the base pass, and choose how many add passes you want linked to the base pass. If you want none liked enter 0.</li>
<li>Enter amount of reject passes you want, then supreme passes after that.</li>
</ol>

That should be it! If you want only 1 pass for a door, then set 0 for all the passes except a supreme, then set that pass up. I might make an option for the very beginning of the pass setup for simplified setup (the same as it was previously), so if you are only setting 1 pass per door, you don't have to keep going through every single pass type.