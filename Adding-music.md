If you follow the [[setup instructions|Running]], then your music should live in folder `~/Radio/music`.  To make more files available for playback, first copy them to that folder.  (File names and subfolder structure does not matter, make it comfortable for you.)  Then you have two options:

1. Restart the container.  The start-up script will find all files that were added or removed and update the database.  This is OK for home stations where downtime is acceptable.
2. Use the [[management console|Managing]] to update the database.  This means no downtime and is generally a better practice.

First option example:

```
$ cp -R ~/Music/ ~/Radio/Music/
$ docker kill ardj
$ ~/start-radio.sh
```

Next: [[Using the management console|Managing]].