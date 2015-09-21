# How to Guide to building Cavewhere

The following platforms are support by this guide:
* [Ubuntu 14.04 64bit](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#build-environment---ubuntu-1404-64bit)
* [Mac OS X (10.8 or greater)](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#mac-os-x)
* [Windows 7](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#windows-7)

Build without Qt Creator and instead use the command line using [QBS](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#building-on-the-command-line-with-qbs)

This guide assumes you have no development software installed on your machine. If have development software install, such as Qt 5, you can probably skip several steps.

## Build Environment - Ubuntu 14.04 64bit

_Although this guide is written for Ubuntu, you probably can easily port the steps to other Linux distributions._

### Fire up a terminal  
### Install Developer tools

Installs Dependancies (clang, git):

`sudo apt-get install clang-3.5 build-essential git libc++1 libc++-dev` 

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

_Optional, but you'll have to install QBS and [build on the command-line](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#building-on-the-command-line-with-qbs) instead_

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
5. find `qmake`. It should be in ~/Qt5.3.1/5.3/gcc_64/bin
6. Press **Apply**

![QtVersions](images/QtVersion.png)

In the **Kits** make sure it looks like this:

![QtKits](images/kits.png)

### Open cavewhere.qbs

**File->Open**, then open cavewhere.qbs

All *.pro are not maintained and you shouldn't use them.

### Build Cavewhere
Ctrl+B or **Build->Build** Cavewhere or **Build->Build All**

### Run Cavewhere
Cntl+R or **Build->Run**

## Mac OS X
### Install Developer tools

1. Download and install XCode from the App Store.
2. Install command line tools, [guide](http://stackoverflow.com/questions/9329243/xcode-4-4-and-later-install-command-line-tools)
3. Open a termial and type `clang`

You should get this output:

```
SauceMachine:~ vpicaver$ clang
clang: error: no input files
```

### Install Git
[Download Git](http://git-scm.com/download/mac)

### Download and Install Qt 5.3.1

[Download Qt 5.3.1](http://download.qt-project.org/official_releases/online_installers/qt-opensource-mac-x64-1.6.0-4-online.dmg)

### Download and Install QtCreator 3.2.0 or greater (Optional)

By default, Qt 5.3.1 comes with QtCreator, unfortunately, it comes with on older version of QtCreator that doesn't support QBS as well as QtCreator. You will get QBS errors if a version of QtCreator less than version 3.2.0

_Optional, but you'll have to install QBS and build on [build on the command-line](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#building-on-the-command-line-with-qbs) instead_

[Download Qt 3.2.0](http://download.qt-project.org/official_releases/qtcreator/3.2/3.2.0/qt-creator-opensource-mac-x86_64-3.2.0.dmg)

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

In QtCreator **Qt Creator->About Plugins**, click on QbsProjectManager, and the restart QtCreator

![QbsProjectManager](images/qbsProjectManager.png)

### Setup Kit

A kit stores the current Qt Version and compiler that your'll be building cavewhere off of. Because we install QtCreator as a standalone, we specify the Qt Version and Compiler.

1. Open, **Qt Creator -> Preferences...**
2. Click on **Build & Run**
3. Click on **Qt Versions**
4. Click on **Add..**
5. find `qmake`. It should be in ~/Qt5.3.1/5.3/clang/bin
6. Press **Apply**

![QtVersions](images/QtVersion.png)

In the **Kits** make sure it looks like this:

![QtKits](images/kits.png)

### Open cavewhere.qbs

**File->Open**, then open cavewhere.qbs

All *.pro are not maintained and you shouldn't use them.

### Build Cavewhere
Ctrl+B or **Build->Build** Cavewhere or **Build->Build All**

### Run Cavewhere
Cntl+R or **Build->Run**

## Windows 7
### Install Developer tools

Download and Install [Visual C++ Studio 2010 Express](http://www.visualstudio.com/en-us/downloads#d-2010-express)

### Install Git
[Download Git](http://git-scm.com/download/win)

Use all the default settings in the installer (press _Next_ a bunch of times).

### Download and Install Qt 5.3.1

[Download Qt 5.3.1](http://download.qt-project.org/official_releases/qt/5.3/5.3.1/qt-opensource-windows-x86-msvc2010_opengl-5.3.1.exe)

### Download and Install QtCreator 3.2.0 or greater (Optional)

By default, Qt 5.3.1 comes with QtCreator, unfortunately, it comes with on older version of QtCreator that doesn't support QBS as well as QtCreator. You will get QBS errors if a version of QtCreator less than version 3.2.0

_Optional, but you'll have to install QBS and build on [build on the command-line](https://github.com/Cavewhere/cavewhere/wiki/How-To-Build#building-on-the-command-line-with-qbs) instead_

[Download Qt 3.2.0](http://download.qt-project.org/official_releases/qtcreator/3.2/3.2.0/qt-creator-opensource-windows-x86-3.2.0.exe)

Follow the dialog, by pressing "Next" a whole bunch of times. Once it has finished installing Qt and QtCreator will be install on your computer.

### Get cavewhere source

In windows, the best way to run these commands is through _Git Bash_ and is located in _Start->All Programs->Git->Git Bash_.
Get bash will create a termial window where you run git commands.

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

You can setup your windows ssh keys inside of _Git Bash_.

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
5. find `qmake`. It should be in C:\Qt\5.3\msvc2010_opengl\bin\
6. Press **Apply**

![QtVersions](images/QtVersionWindows.png)

In the **Kits** make sure it looks like this:

![QtKits](images/kitsWindows.png)

### Open cavewhere.qbs

**File->Open**, then open cavewhere.qbs

All *.pro are not maintained and you shouldn't use them.

### Build Cavewhere
Ctrl+B or **Build->Build** Cavewhere or **Build->Build All**

### Run Cavewhere
Cntl+R or **Build->Run**

## Building on the Command Line with QBS

_If you want to develop on the command line without QtCreator (not recommended) you can build Cavewhere with qbs. This guide was targeted for Ubuntu but the same steps apply for windows and mac._ 

### Download and Install QBS

[QBS 1.3.0 Linux / Mac](http://download.qt-project.org/official_releases/qbs/1.3.0/qbs-1.3.0.src.tar.gz)

```
tar -zxvf qbs-1.3.0.src.tar.gz
~/Qt5.3.1/5.3/gcc_64/bin/qmake qbs.pro
make
sudo make install
```

### Setup QBS
For more details see QBS documentation for [Configuring](http://qt-project.org/doc/qbs-1.3/configuring.html) and [Managing Qt Versions](http://qt-project.org/doc/qbs-1.3/qt-versions.html)

`qbs setup-toolchains --detect`

`qbs setup-qt ~/Qt5.3.1/5.3/gcc_64/bin/qmake qt5-3-1`

`qbs config profiles.qt5-3-1.baseProfile clang`

`qbs config defaultProfile qt5-3-1`

You have now setup up the _qt5-3-1_ profile with the clang compiler.

### Building with QBS

```
cd cavewhere
qbs
```

### Run Cavewhere with QBS

`qbs run --products Cavewhere`