The recommended way of running the station is to use the prepackaged Docker container.  It contains all components required to run the station: ardj, icecast and ezstream, all properly configured.  There are some default media files for you to see that the station is actually running.

To run the station, use the following command.  If you don't have Docker installed, please read the [official instructions](https://docs.docker.com/get-docker/).  Here's an example for a Linux setup:

```
$ docker run --rm --name ardj -p 8000:8000 umonkey/ardj

Populating /app/data with pre-defined files.
'/app/data.dist/README.md' -> '/app/data/README.md'
'/app/data.dist/ardj.yaml' -> '/app/data/ardj.yaml'
'/app/data.dist/ezstream.xml' -> '/app/data/ezstream.xml'
'/app/data.dist/icecast2.xml' -> '/app/data/icecast2.xml'
'/app/data.dist/ices.conf' -> '/app/data/ices.conf'
'/app/data.dist/music/successful_install.ogg' -> '/app/data/music/successful_install.ogg'
'/app/data.dist/music/failure.flac' -> '/app/data/music/failure.flac'
'/app/data.dist/music/stefano_mocini_leaving_you_failure_edit.ogg' -> '/app/data/music/stefano_mocini_leaving_you_failure_edit.ogg'
'/app/data.dist/music/successful_install.flac' -> '/app/data/music/successful_install.flac'
'/app/data.dist/music/cubic_undead.mp3' -> '/app/data/music/cubic_undead.mp3'
'/app/data.dist/music' -> '/app/data/music'
'/app/data.dist/playlist.yaml' -> '/app/data/playlist.yaml'
Initializing the database...
Scanning the music folder...
Found 3 new files.
Starting the components...
2022-03-11 14:52:56,076 INFO Set uid to user 0 succeeded
2022-03-11 14:52:56,081 INFO RPC interface 'supervisor' initialized
2022-03-11 14:52:56,081 CRIT Server 'unix_http_server' running without any HTTP authentication checking
2022-03-11 14:52:56,081 INFO supervisord started with pid 1
2022-03-11 14:52:57,086 INFO spawned: 'icecast' with pid 17
2022-03-11 14:52:57,092 INFO spawned: 'ezstream' with pid 18
2022-03-11 14:52:57,093 INFO spawned: 'scrobbler' with pid 19
2022-03-11 14:52:57,095 INFO spawned: 'server' with pid 20
ezstream: Warning: /app/data/ezstream.xml is group and/or world readable
ezstream: Connected to http://localhost:8000/music.mp3
ezstream: Using program '/app/bin/ardj-next-track' to get filenames for streaming
2022-03-11 14:52:58,505 INFO success: icecast entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2022-03-11 14:52:58,505 INFO success: ezstream entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2022-03-11 14:52:58,505 INFO success: scrobbler entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2022-03-11 14:52:58,505 INFO success: server entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
...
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