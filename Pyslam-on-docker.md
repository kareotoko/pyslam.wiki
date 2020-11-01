# PY-SLAM on docker (Host:Mac)
--------------------
Contents:
1. Dockerfile
2. Host terminal
3. Container
--------------------
### Note: The problem that we are still encounter is forwarding GUI from docker container to the Mac Host. The reason perhaps is on OpenGL, everytime we run `glxgears` the FPS has strange number. 
--------------------

## Dockerfile

    ## Install main operating system
    FROM ubuntu:18.04
    
    ## Add the four main repositories
    RUN add-apt-repository main
    RUN add-apt-repository universe
    RUN add-apt-repository restricted
    RUN add-apt-repository multiverse
    
    ## Setup your sources.list
    RUN su -c "echo 'deb http://ppa.launchpad.net/git-core/ppa/ubuntu bionic main' > /etc/apt/sources.list.d/git.list"
    
    ## Set up your keys
    RUN apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv-keys A1715D88E1DF1F24
    
    ## Update the system
    RUN apt-get update 
        
    ## Install prerequirement package for x11 / x- display server (Host: MacOS)
    RUN apt-get install -y x11-apps  
    
    ## Install pip3
    RUN pip3 install --upgrade pip
    RUN pip install example --use-feature=2020-resolver
    
    ## Install python3 packages
    RUN apt-get install -y python3-sdl2 libprotobuf-dev libeigen3-dev libopencv-dev
    
    ## Add username (example: Cellid)
    RUN useradd -md /home/cellid -s /bin/sh cellid
    RUN passwd -u -d cellid
    RUN usermod -aG sudo cellid
         
    ## Install additional packages including your favorit editor (ex: emacs)
    RUN apt-get install -y xauth xorg mesa-utils git sudo apt-utils gnupg gnupg1 gnupg2 gnupg-utils xserver-xorg-video-all dbus-x11 x11-xserver-utils emacs curl
    
    ## Clone PY-SLAM git
    RUN git clone --recursive https://github.com/kareotoko/pyslam.git /home/cellid/pyslam
    RUN chown -R cellid:cellid /home/cellid


#### Copy above code and paste it on a new file named `Dockerfile`

## Host terminal (Mac)
 1. Build an image from `Dockerfile`
    * $`docker build -t py-slam-image`

 2. Install XQuartz
    * $`brew cask install xquartz`

 3. update PATH 
    * $`export PATH=$PATH:/opt/X11/bin:/usr/X11/bin`

 4. Setting up XQuartz
    - Launch XQuartz
    - Go to __Preferences__ > __Security__ > "__Allow connections from network clients__" is checked
    - Restart XQuartz, keep it alive.
      - NB: After restarting XQuartz, you can run `netstat -an | grep -F 6000` to find out that XQuartz has opened port 6000. This is actually how your docker container will be communicating with XQuartz on the host. 

## Usage
### Host
##### Everytime we want to run x11
 1. Make sure X11 is accepting connections from  host with $```xhost +localhost && export HOSTNAME=`hostname` ```
 2. Test it from your host (Mac) terminal with $`xeyes` $`glxgears`
 3. Test it from your container $`docker run -it --rm -e DISPLAY=host.docker.internal:0 py-slam-image xeyes`, change `xeyes` to `glxgears` for second test
 4. Run a container from built image $`docker run -it -e DISPLAY=host.docker.internal:0 --name py-slam py-slam-image`

### Container
 1. Sign in as a cellid username $`su - cellid`
 2. Open bash shell $`bash`
 3. Go to pyslam directory $`cd pyslam`
 4. Install for all requirement $`. install_basic.sh`
    * notes:
      * make sure that all file in pyslam already under ownership of a user not a root
      * if you don't have so much ram, considering to change make -j8 to make -j2 in: pyslam/install_thirdparty.sh and or to increase the CPU, Memory, and SWAP in __Docker Desktop__ > __Preferences__ > __Resources__
 5. Process a KITTI video (in the folder `videos`) using its corresponding camera calibration file (in the folder `settings`), and its groundtruth (in the same videos folder) with $`python3 -O main_vo.py`
