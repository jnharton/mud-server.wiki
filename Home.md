## Introduction

mud-server is a partial MUD (multi-user dungeon) server with some of the necessary internal parts implemented. At the moment it is closer to a MUSH in actual features, though I think the code is clearly headed in a more of a MUD direction now than it was initially (i.e. there are classes and races and a spell or two).

Such things, excluding some of the slightly more obvious include: counting of time (days increments into months and months into years), the beginnings of a primitive weather system that broadcasts weather messages, "theme" support which allows the use of a configuration file to specify the start date and time as well as the year system (reckoning, ex. 'AD' for Anno Dominus -- the year of our lord -- which may be familiar) and specifics names for the months and year, a simple chat system with channels

## Future Features

*Spells* - I'd like to make it so that having a 'passwall' spell is actually viable. [Passwall] (http://www.d20srd.org/srd/spells/passwall.htm) is a D&D spell, you can see some information at the link.
Some framework creation will be necessary, since at the moment only spell objects and a couple instanteous effects are implemented. For instance, there is no hook into the time loop for a timer on a spell. That means there is no convenient way to track when the spell will expire. Perhaps it could be marked with a start time and that time cross checked against duration whenever necessary to determine the remaining time or if the spell should dissipate.

## Missing Features

At present there is no combat system at all, although some of the necessary bits for simplistic weapons and armor do. That is probably one of the more glaring lacks, although it is by no means the only one.

## Other Pages (in the Wiki)

#### Information
* [Features](https://github.com/jnharton/mud-server/wiki/Features)

#### Use
* [Installation & Setup](https://github.com/jnharton/mud-server/wiki/Installation-and-Setup)

#### Design
* [Database Design](http://github.com/jnharton/mud-server/wiki/Database-Design)
* [Colored Output](https://github.com/jnharton/mud-server/wiki/Colored-Output)
* [Commands](https://github.com/jnharton/mud-server/wiki/Commands)
* [Help File Format](https://github.com/jnharton/mud-server/wiki/Help-File-Format)
* [API Specification](https://github.com/jnharton/mud-server/wiki/API-Specification)