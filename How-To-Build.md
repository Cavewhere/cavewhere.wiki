# How to Guide to building Cavewhere (Work in progress) 

The following platforms are support by this guide:
* Ubuntu Linux 64bit
* Mac OS X (10.8 or greater)
* Windows 7

This guide assumes you have no development software installed on your machine. If have development software install, such as Qt 5, you can probably skip several steps.

## Build Environment - Ubuntu 14.04 64bit
1. Fire up a terminal 
2. Install Developer tools

Installs Dependancies (g++, clang, git):

`sudo apt-get install build-essential clang-3.5 git` 

3. Download Qt 

`wget http://download.qt-project.org/official_releases/qt/5.3/5.3.1/qt-opensource-linux-x64-5.3.1.run`

4. Install Qt

    `chmod +x qt-opensource-linux-x64-5.3.1.run`

    `./qt-opensource-linux-x64-5.3.1.run`

Follow the dialog, by pressing "Next" a whole bunch of times. Once it has finished installing Qt and QtCreator will be install on your computer.

5. Get cavewhere source:
git clone git@github.com:Cavewhere/cavewhere.git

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

6. Initialize and update all submodules

`cd cavewhere`

`git submodule init`

`git submodule update`

7. Enable QBS Plugin in QtCreator

In QtCreator Help->About Plugins, click on QbsProjectManager, and the restart QtCreator

![QbsProjectManager](https://www.dropbox.com/s/pqrjf5dro8zmfb1/qbsProjectManager.png?dl=0)
