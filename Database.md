# Overview
The database is the main area where you can manage users, passes, and write cards. Without it, you wouldn't be able to do much. The database runs off of MineOS only at the moment, so it will require a mineos installation

# Functionality
the database has many features that can take some time to understand.

MORE COMING SOON

# Installation
1. Follow Servertine installation (Install MineOS, then Servertine app)
2. Install Security Module on database (following instructions on servertine github)
3. It's fairly simple to do so once you get the hang of it.

# Permissions

These are the following permissions you can use to allow/deny users access to certain features

"all" - access to everything on database including security and sector modules.
"security.*" - access to all security and sector module features.
"security.sector" - All sector module features
"security.varmanagement" - All security module features (technically, I think this does it all)
"security.passediting" - Same as varmanagement, but you cannot add/del/edit users, add/del/edit var types, write card/admin card, or reset uuid.
"security.name" - Edit name of a user
"security.writecard" - Write user to a card
"security.admincard" - Write an admin card
"security.resetuuid" - Reset card uuid (rendering previously written cards of that user useless)
"security.link" - Link a special device (not public yet) to a user.
"security.block" - Block cards from working temporarily 
"security.staff" - Give card staff permissions

If you create passes, you can then assign permissions for those passes by putting the var key at the end. For instance, if a pass was given the key "test", the permission would be "security.test"