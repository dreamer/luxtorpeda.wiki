# Quick overview

Luxtorpeda packages are Git repositories with specific file structure, using GitLab CI to rebuild and publish the packages. They are all stored in [luxtorpeda/packages](https://gitlab.com/luxtorpeda/packages) sub-group on GitLab.

# Creating your first package

### Local Git configuration

All the usual steps involved with settiing up Git are required: uploading you ssh keys to GitLab and configuring your name and email:

    $ git config --global user.name "Your Name"
    $ git config --global user.email "your.email@somewhere.com"

### Local Docker configuration

TODO Create separate page describing initial Docker setup; until then following steps can be used (Fedora only): https://github.com/ValveSoftware/Proton/wiki/Build-instructions-(Fedora)#install-docker

## Bootstrapping a package repo

1. Prepare the package name. It should be the name of a game engine you are packaging, all lowercase, using minus characters (`-`) in place of underscores or whitespace. For example, let's pretend we are packaging an engine called "OpenGame_x" - package name in Luxtorpeda therefore should be: `opengame-x`. In most cases, the package name should reflect the name of engine repository.

2. Clone [package-template](https://gitlab.com/luxtorpeda/package-template) repository from GitLab with few convenience options, using our selected name:

       $ git clone git@gitlab.com:luxtorpeda/packages/template.git -o template opengame-x

    This will clone the template repository, name remote `template` (instead of default `origin` - this will be useful later) and name the local directory `opengame-x`.

3. Run bootstrap script inside the newly cloned repo:

       $ cd opengame-x
       $ ./bootstrap/update

    The script will ask you to confirm the package name and ask for Steam AppIds this game will be used for. AppIds should be a list of space-separated numbers, e.g. `12340 56780`. Bootstrap script will create several files:

    * `.gitlab-ci.yml` - CI configuration, that will automatically build and publish your package using GitLab CI
    * `env.sh` - environment variables, that are sourced in relevant shell scripts
    * `index.html` - html template page for this package; it will be automatically deployed with your package (for human consumption)

    Commit these files:

       $ git add .gitlab-ci.yml env.sh index.html
       $ git commit -m "Bootstrap the package"

    Run `./lint.sh` to verify if your package is in good state so far:

       $ ./lint.sh 
       + shellcheck ./build.sh ./env.sh ./lib.sh ./lint.sh ./package.sh ./run-build.sh
       + pylint bootstrap/start.py
       
       --------------------------------------------------------------------
       Your code has been rated at 10.00/10 (previous run: 10.00/10, +0.00)

    Packages not getting the perfect score are not going to be accepted.

4. Add source code of game engine as Git submodule named `source`.

   If source code of an engine is already included in [luxtorpeda/mirrors/](https://gitlab.com/luxtorpeda/mirrors/) then use relative address `../../mirrors/<project-name>.git`:

       $ git submodule add ../../mirrors/opengame-x.git source

   Otherwise, send a request for mirroring to the Luxtorpeda maintainers, but in the meantime you
   can start work using absolute url:

       $ git submodule add <project-url> source

   Then, commit new submodule:

       $ git commit -m "Add source submodule"

   Relative submodule urls are preferred over absolute ones for multiple reasons:

     * Makes project more independent from specific hosting provider
     * Provides backup of upstream repo
     * Faster CI builds
     * We can use it for patch management (in case we need to modify sources a bit to make them work with Steam)


5. TODO: describe; create repo on GitLab, set it as origin and push (perhaps this should happen before step 4 to make it easier to handle relative submodules)

6. TODO: describe: fill the `build.sh` with build instructions; make adnotation about dependencies not included in docker image

7. TODO: describe: `run-build.sh` to test build your package locally

8. TODO: push to GitLab to test if it builds on CI (time and disk quotas and artifact handling cannot be 100% tested locally)

9. TODO: describe the workflow for submissions