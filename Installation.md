The recommended way of running the station is to use the prepackaged Docker container.

You need to [install Docker](https://docs.docker.com/get-docker/) which ever way is recommended for your OS, then run the station.  Here's an example for a Linux station:

```
$ docker run --rm --name ardj -p 8000:8000 -v $PWD/data:/app/data umonkey/ardj
```