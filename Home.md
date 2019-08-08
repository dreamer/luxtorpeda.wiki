# Project goals

TODO: Describe goals and priorities

# Technical overview

Luxtorpeda consists of 3 components: 

* Build infrastructure used for packaging open-source game engines
* Steam Play compatibility tool used for installing those packages
* Steam Runtime Docker image that provides a necessary build environment

### Compatibility tool

[GitLab mirror](https://gitlab.com/luxtorpeda/luxtorpeda), [GitHub mirror](https://github.com/dreamer/luxtorpeda)

The tool itself is used for automatically installing and downloading game packages inside the Steam client.

*Caution: this project is in very early stages of development, so expect a lot of crucial features missing, such as automatic updates or desktop integration.*

### Docker image

[Luxtorpeda Organization on DockerHub](https://cloud.docker.com/u/luxtorpeda/), [Docker images](https://hub.docker.com/r/luxtorpeda/steam-runtime-amd64-beta/tags)

This is [Valve's Steam Runtime](https://github.com/ValveSoftware/steam-runtime) Docker image pre-built and published on DockerHub with some additional build-time dependencies included. More detailed information in [Docker Image](https://github.com/dreamer/luxtorpeda/wiki/Docker-Image) article.

### Packages and build infrastructure

[Luxtorpeda Organization on GitLab](https://gitlab.com/luxtorpeda/)

GitLab provides build and hosting infrastructure for all packages. Each supported game engine has [mirror repo](https://gitlab.com/luxtorpeda/mirrors/) and [package repo](https://gitlab.com/luxtorpeda/packages/); package repositories use GitLab CI for automatic builds and deployment.