## 'Installing' the server ##

In theory, to 'install' the server is super easy, just download a zip of the source code and run:

```
compile.cmd
```

That should ask Java to compile the source (to bytecode) and output *.class files and then run the main class. Ideally there will be a an actual pre-built jar that you can download at somepoint build/*.jar, but no such thing currently exists.

Note: The code will create the necessary folders in the same directory where you run the class files, but right now you'd have to download my supplied data files and/or create your own by hand based on them. Hopefully in the future I will supply some kind of standard empty database or make the code generate such things.

## Setup the server

Mostly, you just need to ensure the existence of certain data files, and then you should be able to run the program (post-compilation) without any trouble.

At the moment, settings have to be manually adjusted in the source code, or manually entered every time the server is restarted. This is not ideal, but will have to do for now.

## Running the server

Simple. (see below)

```
Usage: java -jar MUDServer.jar [--port <portnumber>] [--debug]

    --port  <port number> Specify the port for the server to listen on, default is ?
    --debug               Enable debugging messages
```