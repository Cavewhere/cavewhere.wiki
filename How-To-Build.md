# How to Guide to building Cavewhere (Work in progress) 

The following platforms are support by this guide:
* Ubuntu Linux 64bit
* Mac OS X (10.8 or greater)
* Windows 7

This guide assumes you have no development software installed on your machine. If have development software install, such as Qt 5, you can probably skip several steps.

## Build Environment - Ubuntu 14.04 64bit
### Fire up a terminal  
### Install Developer tools

Installs Dependancies (clang, git):

`sudo apt-get install clang-3.5 git` 

### Install OpenGL Development Libraries

You can install Mesa Drivers, Nvidia drivers, or AMD drivers (choose one). 

Mesa (software accelerated, use this one if you don't know)

`sudo apt-get install mesa-common-dev`

`sudo apt-get install libglu1-mesa-dev -y`

Nvidia (for nvidia graphics cards only)

`sudo apt-get install nvidia-current-dev`

AMD (for AMD graphics cards only)

[Guide to install AMD Graphics Drivers](https://help.ubuntu.com/community/BinaryDriverHowto/AMD)

If you're running Ubuntu through Parallels, you'll have to update the symbolic link to 

`sudo ln -s /var/lib/parallels-tools/.backup/.libgl/libGL.so.1.2.0 /usr/lib/x86_64-linux-gnu/mesa/libGL.so`

If you OpenGL enviroment isn't setup correctly, you my have to change symbolic link `/usr/lib/x86_64-linux-gnu/mesa/libGL.so` to a linking error, when clang++ can't find `GL`

### Download and Install Qt 5.3.1

    `wget http://download.qt-project.org/official_releases/qt/5.3/5.3.1/qt-opensource-linux-x64-5.3.1.run`

    `chmod +x qt-opensource-linux-x64-5.3.1.run`

    `./qt-opensource-linux-x64-5.3.1.run`

### Download and Install QtCreator 3.2.0 or greater (Optional)

By default, Qt 5.3.1 comes with QtCreator, unfortunately, it comes with on older version of QtCreator that doesn't support QBS as well as QtCreator. You will get QBS errors if a version of QtCreator less than version 3.2.0

_Optional, but you'll have to install QBS and build on command-line instead_

`wget http://download.qt-project.org/official_releases/qtcreator/3.2/3.2.0/qt-creator-opensource-linux-x86_64-3.2.0.run`

`chmod +x qt-creator-opensource-linux-x86_64-3.2.0.run`

`./qt-creator-opensource-linux-x86_64-3.2.0.run`


Follow the dialog, by pressing "Next" a whole bunch of times. Once it has finished installing Qt and QtCreator will be install on your computer.

### Get cavewhere source

`git clone git@github.com:Cavewhere/cavewhere.git`

If this step fails to work and get the issue below. You need to setup a github account with the correct ssh keys. It's important to setup your cavewhere build with ssh for checking out submodules.

    Cloning into 'cavewhere'...
    The authenticity of host 'github.com (192.30.252.131)' can't be established.
    RSA key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.
    Are you sure you want to continue connecting (yes/no)? yes
    Warning: Permanently added 'github.com,192.30.252.131' (RSA) to the list of known hosts.
    Permission denied (publickey).
    fatal: Could not read from remote repository

    Please make sure you have the correct access rights and the repository exists.

To resolve this issues:
* Get a github account
* Follow this [guide](https://help.github.com/articles/generating-ssh-keys) to setup you ssh keys

### Initialize and update all submodules

`cd cavewhere`

`git submodule init`

`git submodule update`

### Enable QBS Plugin in QtCreator

In QtCreator **Help->About Plugins**, click on QbsProjectManager, and the restart QtCreator

![QbsProjectManager](images/qbsProjectManager.png)

### Setup Kit

A kit stores the current Qt Version and compiler that your'll be building cavewhere off of. Because we install QtCreator as a standalone, we specify the Qt Version and Compiler. 

1. Open, **Tools -> Options**
2. Click on **Build & Run**
3. Click on **Qt Versions**
4. Click on **Add..**
5. find `qmake`. It should be in ~/Qt5.3.1/5.3/gcc_64/bi
6. Press **Apply**

!(QtVersions)[images/QtVersions.png]

In the **Kits** make sure it looks like this:

!(QtKits)[images/kits.png]

### Open cavewhere.qbs

**File->Open**, then open cavewhere.qbs

All *.pro are not maintained and you shouldn't use them.

### Build Cavewhere
Ctrl+B or **Build->Build** Cavewhere or **Build->Build All**

### Run Cavewhere
Cntl+R or **Build->Run**