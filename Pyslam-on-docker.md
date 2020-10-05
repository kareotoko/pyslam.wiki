# This is my step to build container for Pyslam 
###### ***I could not build and install all pyslam on a single Dockerfile yet so first I build a dockerfile for build prerequst for pyslam then manually inside container I install pyslam***

### 1.  Create a Dockerfile
> `FROM ubuntu:18.04`

> `RUN apt-get update && apt-get install -y dialog apt-utils gnupg gnupg1 gnupg2`

> `RUN apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv-keys A1715D88E1DF1F24`

> `RUN su -c "echo 'deb http://ppa.launchpad.net/git-core/ppa/ubuntu bionic main' > /etc/apt/sources.list.d/git.list"`

> `RUN apt-get update && apt-get install -y git python3-pip wget unzip tar`

> `RUN pip3 install --upgrade pip`

> `COPY tz-data.sh /tmp/tz-data.sh`

> `RUN bash /tmp/tz-data.sh`

> `RUN apt-get install -y python3-sdl2 libprotobuf-dev libeigen3-dev libopencv-dev`

### 2. Set a time zone
- Create a file named `tz-date.sh`
- Write on the file: 
> #set noninteractive installation

> export DEBIAN_FRONTEND=noninteractive

> #install tzdata package

> apt-get install -y tzdata

> #set your timezone

> ln -fs /usr/share/zoneinfo/Asia/Tokyo /etc/localtime

> dpkg-reconfigure --frontend noninteractive tzdata
- Put in the same folder with Dockerfile
### 3. Build an image
`docker built -t pyslam .`

## Start from here If you already build the images
Prerequest:

`apt-get emacs`

`pip install example --use-feature=2020-resolver`
### 4. Run a container from above image
- If you run container under MacOS:

`docker run -it -e DISPLAY=$IP:0 -e XAUTHORITY=/.Xauthority --net host -v /tmp/.X11-unix:/tmp/.X11-unix -v ~/.Xauthority:/.Xauthority --name tespyslamxhost pyslam bash`

note: read [this](https://techsparx.com/software-development/docker/display-x11-apps.html) before for pre-request

### 5. Create a user name, group, etc
* follow [this](http://www.upubuntu.com/2011/07/how-to-create-new-user-account-from.html)

`useradd cellid`

`passwd cellid`

`mkdir /home/cellid`

`chown -R cellid /home/cellid`

`chgrp -R cellid /home/cellid`

* sudo command has not yet installed, therefore follow [this link](https://www.cyberciti.biz/faq/debian-ubuntu-rhel-centos-linux-bash-sudo-command-not-found/)
and [this](https://linuxize.com/post/how-to-add-user-to-sudoers-in-ubuntu/)

`apt-get install sudo`

- add cellid as sudoers group
		
`usermod -aG sudo cellid`

### 6. Clone git from pyslam
- Sign in as cellid user name
`su - cellid`
- open bash shell
`bash`	
- go to home directory
`cd ~`
- Get pyslam
`sudo git clone --recursive https://github.com/kareotoko/pyslam.git pyslam`
### 7. Install pyslam
- go to pyslam directory
`cd pyslam`
- install pre-request for cmake
`sudo apt-get install build-essential cmake`
- install base on your need
`. install_all.sh`
 
notes: 
- make sure that all file in pyslam already under ownership of user not root
- considering to adjust "make -j8" to "make -j2" if you don't have so much ram, such as in: pyslam/install_thirdparty.sh and also increase the CPU, Memory, and SWAP in Docker Desktop>Preferences>Resources

See [this](https://jtreminio.com/blog/running-docker-containers-as-current-host-user/) for make current host user to running container