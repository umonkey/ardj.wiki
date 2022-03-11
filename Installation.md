The recommended way of running the station is to use the prepackaged Docker container.  It contains all components required to run the station: ardj, icecast and ezstream, all properly configured.  There are some default media files for you to see that the station is actually running.

To run the station, use the following command.  If you don't have Docker installed, please read the [official instructions](https://docs.docker.com/get-docker/).  Here's an example for a Linux setup:

```
$ docker run --rm --name ardj -p 8000:8000 umonkey/ardj
...
2022-03-11 14:52:58,505 INFO success: icecast entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2022-03-11 14:52:58,505 INFO success: ezstream entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2022-03-11 14:52:58,505 INFO success: scrobbler entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2022-03-11 14:52:58,505 INFO success: server entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
```

When the container is running, you can connect to the stream and listen to the packaged audio:

```
$ mplayer http://127.0.0.1:8000/music.mp3

> mplayer http://127.0.0.1:8000/music.mp3
MPlayer 1.3.0 (Debian), built with gcc-9 (C) 2000-2016 MPlayer Team
do_connect: could not connect to socket
connect: No such file or directory
Failed to open LIRC support. You will not be able to use your remote control.

Playing http://127.0.0.1:8000/music.mp3.

Name   : ARDJ based radio
Genre  : Music
Website: http://umonkey.net/ardj/
Public : yes
Bitrate: 128kbit/s
Cache size set to 320 KBytes
Cache fill:  0.00% (0 bytes)   
ICY Info: StreamTitle=''Leaving You (ardj failure edit)' by 'Stefano Mocini'';
```

You can use your favorite music player instead of mplayer.  Some music should be playing along with the announcement that the station needs to be configured.  This means, that instead of the built in playlists and music, you should add your own.  You should start with creating an empty folder and mounting it to the container, like this:

```
$ mkdir -p ~/radio
$ docker run --rm --name ardj -p 8000:8000 -v ~/radio:/app/data umonkey/ardj
...
```

Now, the folder `~/radio` will be populated with the example configs and media files, which you can edit and replace according to your taste.