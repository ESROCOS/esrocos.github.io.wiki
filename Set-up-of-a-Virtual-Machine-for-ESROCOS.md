# Platform selection and rationale

The usage of a Virtual Machine (VM) to develop ESROCOS facilitates the integration of the work of the project participants by providing a common development environment with the external dependencies already installed.

The ESROCOS software has the following dependencies that must be installed beforehand:

* The [TASTE framework](https://taste.tuxfamily.org/). TASTE follows a rolling release strategy, so the current version should be installed.
* The [ROS framework](http://wiki.ros.org/). The version ROS 'Melodic Morenia' version (latest LTS release) should be used.

Initially, a VM with Ubuntu 16.04 LTS was proposed as reference development platform. However, due to package inconsistencies, this was replaced with a VM based on [Debian 9 64-bit](https://www.debian.org/distrib/).

The reason is that Debian 9 is the reference platform for the TASTE framework (the current TASTE version targets Debian 32-bit, but it will migrate to 64-bit in the near future). In addition, Debian 9 is a supported platform for ROS Melodic.

# Setup of the VM
## Preliminary setup

The specific steps needed to install TASTE in a Debian 9 VM are detailed below. These steps assume a Debian 9 system with a user named `esrocos`.

Before installing TASTE and ROS, it is necessary to do some initial configuration and install some packages in the system.

1. Install `sudo`, then use the command `visudo` to add the user 'esrocos' to the `/etc/sudoers` file:
```
$ su
$ apt-get install sudo
$ visudo
$ exit
```
2. Make `/bin/bash` the default shell (which by default is `dash`); this is needed by the TASTE install scripts:
```
$ sudo rm /bin/sh
$ sudo ln -s /bin/bash /bin/sh
```
3. Install Git, dirmngr (the latter is needed to install ROS):
```
$ sudo apt-get install git dirmngr
```

## Installing TASTE

The generic TASTE installation instructions can be found [here](https://taste.tuxfamily.org/). The TASTE framework is installed in the user's home directory.

> TASTE must be installed in the fixed paths `$HOME/tool-src` and `$HOME/tool-inst`. Do not modify the paths indicated below.

1. Clone the main TASTE repository:
```
$ git clone https://gitrepos.estec.esa.int/taste/taste-setup.git tool-src
```
2. Update TASTE to the latest versions of its components and install the binary tools in the `~/tool-inst` directory using the `Update-TASTE.sh` script (note that `/bin/bash` must have been set as default shell; see above):
```
$ cd ~/tool-src
$ sudo -E ./Update-TASTE.sh
```
3. Change the ownership of the files created by the update script to the user 'esrocos':
```
$ sudo chown -R esrocos:esrocos ~/tool-src ~/tool-inst ~/.local
```
4. Set up the account configuration to load the `.bashrc.taste` at shell startup, to set the environment variables for TASTE. Add the following lines to the file `~/.bashrc`:
```
# TASTE environment
source ~/.bashrc.taste
```
> After the initial TASTE installation, the tools can be updated by repeating steps 2 and 3.

ESROCOS makes use of some TASTE features and bug fixes that have not yet been incorporated to the mainline. At the time of writing, these features can be installed by using the **branch TASTE-9.1** of the main TASTE repository. To do this, **step 2** should be modified as follows:
```
$ cd ~/tool-src
$ git checkout TASTE-9.1
$ sudo -E ./Update-TASTE.sh
```

## Install ROS 'Melodic'

ESROCOS includes some capabilities to interact with ROS components and tools, so that space robotics applications can leverage existing assets. To use these capabilities, a ROS installation is required.

> Due to a dependency conflict between OROCOS and ROS in Debian 9, ROS should be installed from source and it should be avoided to install unnecessary packages. The conflict affects the Debian package `libssl-dev`. In the current version of Debian 9, OmniORB-4 (used by OROCOS) requires libssl 1.0, while some ROS packages require libssl 1.1. While it both versions can be installed simultaneously, the development files of `libssl-dev` for versions 1.0 and 1.1 are incompatible.
>
> Fortunately, this incompatibility affects only the build stage. Once ROS is built, the conflicting package can be removed without affecting the operation of the system.

The detailed instructions to install ROS 'Melodic' from sources can be found [here](http://wiki.ros.org/melodic/Installation/Source).

The installation for use with ESROCOS is described below:

**IMPORTANT:** Run the setup in a new terminal (this is necessary to avoid that the ESROCOS autoproj environment interferes with the build).

1. Install build requisites:
```
$ sudo apt-get install python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential
```
2. Initialize `rosdep`:
```
$ sudo -E rosdep init
$ rosdep update
```
3. Create a `catkin` workspace (the suggested location is `~/ros_catkin_ws`):
```
$ mkdir ~/ros_catkin_ws
$ cd ~/ros_catkin_ws
```
4. Prepare the installation with the required packages. The recommended setup is a barebones ROS installation (**ros_comm**), with a set of visualization tools (**rviz**, **rqt**) and URDF support (**xacro**):
```
$ rosinstall_generator ros_comm rviz rqt xacro joint_state_publisher robot_state_publisher --rosdistro melodic --deps --tar > melodic-esrocos.rosinstall
$ wstool init -j8 src melodic-esrocos.rosinstall
```
> If `wstool init` fails or is interrupted, it can be resumed by running `wstool update -j 4 -t src`.
5. Resolve dependencies:
```
$ rosdep install --from-paths src --ignore-src --os=debian:stretch --rosdistro melodic
```
> Check if the dependencies will **remove** any package, which is an indication of possible conflicts.
6. Build the `catkin` workspace:
```
$ ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release
```
To load the installed ROS environment and use the available tools and components, load the file `~/ros_catkin_ws/install_isolated/setup.bash`. It is possible to do this in the `~/.bashrc` file, so that the ROS environment is set up automatically. To do this, add the following lines to `~/.bashrc`:
```
# Load ROS environment
source ~/ros_catkin_ws/install_isolated/setup.bash
```
> Once ROS is installed, the ESROCOS setup will remove the conflicting packages preventing ROS from being built again. If rebuilding ROS is needed, repeat **step 5** and remove the conflicting packages. On the ESROCOS side, running `autoproj osdeps` will invert the process. `apt-get` can be used to remove specific conflicting packages, such as `libssl-dev`.

## Install Ruby
The ESROCOS install process uses `autoproj`, which needs Ruby (version > 2.1). Install the following:
```
$ sudo apt-get install ruby2.3-dev
```

# Additional configuration information
## Proxy settings

If your local network uses a proxy, it will be necessary to configure the Debian system to enable the tools that require Internet access to work (Git, apt-get, etc.).

In the Debian 9 system, the proxy must be set in the following places:

1. Environment variables in the user's shell configuration file, `~/.bashrc` (define both uppercase and lowercase, just in... case):
```
export http_proxy="<PROXY_URL>:<PORT>/"
export https_proxy="<PROXY_URL>:<PORT>/"
export ftp_proxy="<PROXY_URL>:<PORT>/"
export HTTP_PROXY="<PROXY_URL>:<PORT>/"
export HTTPS_PROXY="<PROXY_URL>:<PORT>/"
export FTP_PROXY="<PROXY_URL>:<PORT>/"
```
2. Global Git configuration for the user, in the `~/.gitconfig` file:
```
[http]
    proxy = <PROXY_URL>:<PORT>
[https]
    proxy = <PROXY_URL>:<PORT>
```
3. System apt settings in `/etc/apt/apt.conf.d/80proxy` (create the file if it does not exist):
```
Acquire::http::proxy "<PROXY_URL>:<PORT>/";
Acquire::ftp::proxy "<PROXY_URL>:<PORT>/";
Acquire::https::proxy "<PROXY_URL>:<PORT>/";
```
4. System settings, accessible from the desktop menu, e.g., at _System > Preferences > Internet and Network > Network Proxy_ (the location might vary depending on the selected desktop manager).

## TinyXML2 issue in ROS on Debian 9

The version of TinyXML2 currently included in Debian 9 (package libtinyxml2 version 4.0.1-1) contains a bug that affects the operation of ROS. The issue manifest in errors parsing the `manifest.xml` files of the ROS packages.

This issue can be solved by installing a newer version of the package, e.g., `libtinyxml2-4_4.0.1-2_amd64.deb` for Debian 64 bit, which can be downloaded from [here](http://repos.ros.org/repos/ros_bootstrap/pool/main/t/tinyxml2/). The package can be manually installed with the `dpkg -i` command.

Installing this package may cause conflicts with the package `libtinyxml-dev`. If necessary, it is possible to switch between the two packages.

