### Interchangeable "Theme" files

So, what's a theme?

Well, a theme is a file that defines some stuff, like month names (hardcoded to 12 for now in the source code), year names, named dates (i.e. holidays, etc), a reckoning (you know like A.D - Anno Domini and in the case of D&D, DR - Dale Reckoning) currently limited in length. Admittedly, there isn't much in the way of safeguards defining name lengths etc. It also includes a way to specify a particular MOTD file (maybe banner would be a better name), although the code doesn't use it at the moment. Also, it specifies start date, although that is perhaps too specific to a particular instance of a game to belong there.

### Dynamically editable help files (No restart required to update them in-game)

Okay, so a primitive line editor is fairly painful to use (boo!), but if you have direct access to the game's files you can just use a normal text editor (yay!). Once you've edited the file to your heart's content, you can type 'help @reload' from inside the game (or if you want to, you can restart the game) and it will reload the help files. Just test the changes with 'help <command/command alias>' to see the changes.
* Help files are currently named after the original name of the command, so the command '@dig' would have '@dig.txt' for the name it's help file.
* Help files only exist at present for commands.

## Improvements

*Spells* - I'd like to make it so that having a 'passwall' spell is actually viable. [Passwall] (http://www.d20srd.org/srd/spells/passwall.htm) is a D&D spell, you can see some information at the link.
Some framework creation will be necessary, since at the moment only spell objects and a couple instanteous effects are implemented. For instance, there is no hook into the time loop for a timer on a spell. That means there is no convenient way to track when the spell will expire. Perhaps it could be marked with a start time and that time cross checked against duration whenever necessary to determine the remaining time or if the spell should dissipate.

## Missing Features

At present there is no combat system at all, although some of the necessary bits for simplistic weapons and armor do. That is probably one of the more glaring lacks, although it is by no means the only one.
A feature list: