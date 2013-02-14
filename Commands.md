The vast majority of the basic commands are implemented in this form:

```
cmd_<name>(String arg, Client client) { ... }
```

*<name> is replaced with the name of the command or something that describes what it does

However, the interpreting code uses an if-elseif-else loop which gets longer and more cumbersome with every
additional command. In order to avoid this to an extent, an alternate mechanism is provided for extending the command set beyond the basics. There is an abstract class named Command. You can add a command to the system by writing a subclass of Command such as WhereCommand (a 'where' command in this system). Command has two abstract methods (subclasses must implement them). Their method signatures are as below:

```
public abstract void execute(String arg, Client client);

public abstract int getAccessLevel();
```

The first, execute(...), specifies the code that will form the command, while the other allows you to specify a permission level for this command. Once you have created and written this class, then you must add an instance of each of them to the commandMap. After that the command interpreter should, but doesn't yet, simply check to see if your command in is the map (if no other command by that name exists) and execute it, checking against your permissions.