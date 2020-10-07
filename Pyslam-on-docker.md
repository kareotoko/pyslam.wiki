# This is my step to build container for Pyslam
###### ***I could not build and install all pyslam on a single Dockerfile yet so first I build a dockerfile for build prerequst for pyslam then manually inside container I install pyslam***

### 1.  Create a Dockerfile 

#### *update
adding username and clone the repositories

> `FROM ubuntu:18.04`

> `RUN apt-get update && apt-get install -y dialog apt-utils gnupg gnupg1 gnupg2 x11-apps emacs`

> `RUN apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv-keys A1715D88E1DF1F24`

> `RUN su -c "echo 'deb http://ppa.launchpad.net/git-core/ppa/ubuntu bionic main' > /etc/apt/sources.list.d/git.list"`

> `UN apt-get update && apt-get install -y git python3-pip wget unzip tar sudo build-essential cmake`

> `RUN pip3 install --upgrade pip`

> `RUN pip install example --use-feature=2020-resolver`

> `COPY tz-data.sh /tmp/tz-data.sh`

> `RUN bash /tmp/tz-data.sh`

> `RUN apt-get install -y python3-sdl2 libprotobuf-dev libeigen3-dev libopencv-dev`

> `RUN useradd -md /home/cellid -s /bin/sh cellid`

> `RUN passwd -u -d cellid`

> `RUN usermod -aG sudo cellid`

> `RUN git clone --recursive https://github.com/kareotoko/pyslam.git /home/cellid/pyslam`

> `RUN chown -R cellid:cellid /home/cellid`

### 2. Set a time zone
- Create a file named `tz-date.sh`
- Write on the file: 
> #set noninteractive installation

> `export DEBIAN_FRONTEND=noninteractive`

> #install tzdata package

> `apt-get install -y tzdata`

> #set your timezone

> `ln -fs /usr/share/zoneinfo/Asia/Tokyo /etc/localtime`

> `dpkg-reconfigure --frontend noninteractive tzdata`
- Put in the same folder with Dockerfile
### 3. Build an image
`docker build -t image_pyslam .`

# Start from here If you already build the images
note: read [this](https://techsparx.com/software-development/docker/display-x11-apps.html) before, and I tried following recent steps [here](https://gist.github.com/paul-krohn/e45f96181b1cf5e536325d1bdee6c949) and also [here](https://gist.github.com/cschiewek/246a244ba23da8b9f0e7b11a68bf3285) but still need time to make it work.

### 4. Run a container from above image
- If you run container under MacOS:

`docker run -it -e DISPLAY=host.docker.internal:0 image_pyslam`

### 5. Install pyslam
- go to pyslam directory
`cd pyslam`
- install, there is several options, such as:
`. install_all.sh`
 
notes: 
- make sure that all file in pyslam already under ownership of a user not a root
- if you don't have so much ram, considering to change `make -j8` to `make -j2` in: `pyslam/install_thirdparty.sh` and or to increase the `CPU, Memory, and SWAP` in `Docker Desktop > Preferences > Resources`