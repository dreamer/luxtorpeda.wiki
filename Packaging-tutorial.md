# Quick overview

Luxtorpeda packages are Git repositories with specific file structure, using GitLab CI to rebuild and publish the packages. They are all stored in [luxtorpeda/packages](https://gitlab.com/luxtorpeda/packages) sub-group on GitLab.

# Creating your first package

## Local Git configuration

All the usual steps involved with settiing up Git are required: uploading you ssh keys to GitLab and configuring your name and email:

    $ git config --global user.name "Your Name"
    $ git config --global user.email "your.email@somewhere.com"

## Bootstrapping a package repo

1. Prepare the package name. It should be the name of a game engine you are packaging, all lowercase, with using minus characters (`-`) instead of underscores or whitespace. For example, let's pretend we are packaging the engine called "OpenGame_x" - package name in Luxtorpeda therefore should be: `opengame-x`. In most cases, the package name should reflect the name of engine repository.

2. Clone [package-template](https://gitlab.com/luxtorpeda/package-template) repository from GitLab with few convenience options, using our selected name:

       $ git clone git@gitlab.com:luxtorpeda/package-template.git -o template opengame-x

    This will clone the template repository, name remote `template` (instead of default `origin` - this will be useful later) and name the local directory `opengame-x`.

3. Run bootstrap script inside the newly cloned repo:

       $ cd opengame-x
       $ ./bootstrap/start.py

    The script will ask you to confirm the package name and ask for Steam AppIds this game will be used for. AppIds should be a list of space-separated numbers, e.g. `12340 56780`.

4. TODO: describe; add engine source code as submodule named `source`

5. TODO: describe; commit generated changes

6. TODO: describe; create repo on GitLab, set it as origin and push

7. TODO: describe; fill the `build.sh` with build instructions

8. TODO: describe; how to test the build using Steam Runtime and local docker image

TODO: describe the workflow for submissions