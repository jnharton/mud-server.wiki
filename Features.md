A feature list:

### Interchangeable "Theme" files

So, what's a theme?

Well, a theme is a file that defines some stuff, like month names (hardcoded to 12 for now in the source code), year names, named dates (i.e. holidays, etc), a reckoning (you know like A.D - Anno Domini and in the case of D&D, DR - Dale Reckoning) currently limited in length. Admittedly, there isn't much in the way of safeguards defining name lengths etc. It also includes a way to specify a particular MOTD file (maybe banner would be a better name), although the code doesn't use it at the moment. Also, it specifies start date, although that is perhaps too specific to a particular instance of a game to belong there.

### Dynamically editable help files (No restart required to update them in-game)

Okay, so a primitive line editor is fairly painful to use (boo!), but if you have direct access to the game's files you can just use a normal text editor (yay!). Once you've edited the file to your heart's content, you can type 'help @reload' from inside the game (or if you want to, you can restart the game) and it will reload the help files. Just test the changes with 'help <command/command alias>' to see the changes.
* Help files are currently named after the original name of the command, so the command '@dig' would have '@dig.txt' for the name it's help file.
* Help files only exist at present for commands.