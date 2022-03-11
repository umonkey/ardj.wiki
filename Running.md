To run the station, after [[installing the required components|Installation]], you need the following:

1. Create a folder where your config, playlist, database and music files will live.
2. Create a script that runs the station.
3. Connect to the audio stream.

You can simplify this by using a script like this:

```
#!/bin/sh
mkdir -p ~/Radio
exec docker run --rm -p 8000:8000 -v $HOME/Radio:/app/data --name ardj umonkey/ardj:latest
```

This script will create a folder for your music files, download the ardj container, and run it.  When the station is running, you can connect to it with your favorite music player, like this:

```
$ mplayer http://127.0.0.1:8000/music.mp3
```

You should now hear some music and announcements that you need to configure the station.

Next: [[Adding music]].