The **management console** allows you to control the station in different ways.

The console is currently only available as a command line interface.  You need to [[run the station|Running]], then attach to the running Docker container, like this:

```
$ docker exec -it ardj console
Starting the interactive jabber-like CLI, press ^D to quit.
You are identified ad "console".
ardj# 
```

You can then use multiple management commands.  Start with `help` to get a clue.