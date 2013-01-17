## Basics

The database used for the game consists simply of a text file named "db.txt". Within it is is a collection
of lines, each of which specifies information for a MUDObject (or one of it's subclasses). The data is represented as individual fields separated by the '#' symbol. Some fields consist of comma separated values, often array data, where the text between each pair of commas is an element. If the line is prefixed with an ampersand symbol, '&', the line will be partially ignored when the database is loaded, which process will be described further below.

## More Details

Example (a player):

> 19#Nathan#P#This is an admin, it is also a player and a builder.#8#ckfpgtcnckvpgttqvgxcvequktfk#12,12,12,12,12,12#25,950,0,0#4#3#10

* 19 <- The Database Reference Number (DBRef), equivalent to the line number in the text file.
* Nathan <- The name of the object, in this case it is the name of a player.
* P <- The single character 'flag' (see Flags) that indicates this is Player Object
* This is an admin,.... <- A description of the object
* 8 <- The location of the object, which is also a Database Reference Number (DBRef), referring to the object this object is located within (generally a Room).

*Not every line is identical, despite a certain level of similarity. Essentially the first 6 fields are identical for every object (MUDObject) and any additional fields belong to or describe data for a particular unique type.

## Loading the Database

Coming Soon!