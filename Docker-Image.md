* https://hub.docker.com/r/luxtorpeda/steam-runtime-amd64-beta/tags
* Instructions how to re-create the image are in [luxtorpeda/runtime](https://gitlab.com/luxtorpeda/runtime) repo
* repo used: http://repo.steampowered.com/

The latest image release is `luxtorpeda/steam-runtime-amd64-beta:lux-190812-1`.

Compared to vanilla Docker image from Valve it contains additional packages:

* `automake`
* `g++-5`
* `g++-5-multilib`
* `gcc-5`
* `git`
* `python3`
* `tree`
* `unzip`
* `yasm`
* `zip`
* `libgnutls-dev`

GCC is set as default compiler for C and C++:

    $ cc --version
    gcc (SteamRT 5.4.0-7.really.6+steamrt1.2+srt2) 5.4.1 20160803
