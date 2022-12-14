# ESROCOS Installation Instructions
Instructions how to install the ESROCOS development environment on your PC.
Tested environments: Ubuntu 18 and Ubuntu 20.
The following instructions are based on the installation on a Lubuntu 20 VM.

## 1. Install TASTE
ESROCOS is based on the [TASTE framework](https://taste.tools/). 
To install it, first install PySide2: 

```
sudo apt-get install python3-pip
pip3 install PySide2
```
Then you can follow the instructions for the Native installation. 

```
git clone https://gitrepos.estec.esa.int/taste/taste-setup.git tool-src
cd tool-src
git checkout feature_buster
./Update-TASTE.sh
```
Keep in mind that the latest tested commit was `091716ca`.

Finally you can add the following line to .bashrc:
`source ~/.bashrc.taste`

Then close the current terminal and open a new one, to ensure the environment is updated

## 2. Install ESROCOS
Download and run the ESROCOS install script with the following commands: 
```
git clone https://github.com/ESROCOS/buildconf.git esrocos_buildconf_tmp  # you can remove this folder afterwards
cd esrocos_buildconf_tmp
git checkout ubuntu20  
sh install_esrocos.sh
```


### Known issue - Ruby Installation

ESROCOS requires ruby 2.5, and the script uses RVM to install this version. 

If the script successfully installed RVM but then fails with the message `rvm:command not found`, it may only be needed to **open a new terminal and run the install_esrocos.sh script again**.

If it still fails in the new terminal, try: 
```
source /home/peraspera/.rvm/scripts/rvm 
rvm install 2.5
/bin/bash –login
rvm use 2.5
```
And then retry install_esrocos.sh

### Other issues
The script should install autoproj, and then start to pull, compile and install a set of ESROCOS components. If you get an error in any of the components, please report it. 

If you can find a fix, you don't need to run the whole install_esrocos.sh script again. You can simply run the `aup` and `amake` commands (you'll need to `source ~/esrocos_workspace/env.sh` to use them). The `aup` command is used to update the components from their source, while `amake` is used to build and install. These commands can be used either at the esrocos_workspace level (for all the components) or at the directory of the specific component that is causing issues. 


## 3. Initialize Workspace
   The ESROCOS installation can now be found in the `~/esrocos_workspace` folder. To setup your ESROCOS workspace and get access to the ESROCOS workflow tools you need to source the `env.sh` file, which is located within your ESROCOS workspace folder.
   ```
   source ~/esrocos_workspace/env.sh
   ```
   You might want to automatically intialize the ESROCOS workspace, everytime you start a terminal. This can be achieved by instructing the shell to automatically source the `env.sh` file.
   ```
   echo "source ~/esrocos_workspace/env.sh" >> ~/.bashrc
   ```

<p style="text-align: center;">
<b>Congratulations, now your ESROCOS installation is ready to be used!</b>
</p>

<!-- OLD
# ESROCOS Installation Instructions
Instruction how to install the ESROCOS development environment on your PC.

## Prerequisites
You will require a working TASTE installation. Currently, we suggest you to use the latest version of the [TASTE Virtual Box image](http://download.tuxfamily.org/taste/). Development and testing of ESROCOS takes place on version 9.0. Installation and usage instructions for TASTE can be found at the [TASTE Community Homepage](http://taste.tuxfamily.org/).

## Instruction
1. Start TASTE Virtual Machine
2. Within the TASTE Linux System, start a shell
3. cd into tools_src and run Update-TASTE.sh, especially when using the machine for the first time.
4. go back into the home dir and download the bootstrap file
   ```
   wget https://raw.githubusercontent.com/ESROCOS/buildconf/stable/install_esrocos
   ```
5. Execute boot strap file
   ```
   chmod 770 install_esrocos
   ./install_esrocos
   ```
   During the installation process you'll be asked a few questions. Choose the following options:
   * When asked for the access protocoll for git repositories, choose `http`. If you want to use ssh access, make sure you have created an ssh-key via ssh-keygen and associated it with your github.com account.
     ![Git access protocol selection](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/installation/installation-git_source.png)
   * When asked to select an ESROCOS version to install, choose `stable` for the latest tested release, `master` for the latest developments which might contain a greater number of bugs. 
    For a standard installation you should stick to the default options given by the installation script - **but:** within the ROCK section of the installation process make sure to choose the `master` branch instead of `stable` for Ubuntu Versions >= 16.04.

   **HINT:** If you see errors, try the following multiple times:
   ```
   cd esrocos_workspace
   amake -k
   ```
   This will keep on building even in case of errors. Some might resolve, some might not.
6. Initialize Workspace
   The ESROCOS installation can now be found the `~/esrocos_workspace` folder of your TASTE Virtual Box image. To setup your ESROCOS workspace and get access to the ESROCOS workflow tools you need to source the `env.sh` file, which is located within your ESROCOS workspace folder.
   ```
   source ~/esrocos_workspace/env.sh
   ```
   You might want to automatically intialize the ESROCOS workspace, everytime you start a terminal in your TASTE Virtual Box. This can be achieved by instructing the shell to automatically source the `env.sh` file.
   ```
   echo "source ~/esrocos_workspace/env.sh" >> ~/.bashrc
   ```

<p style="text-align: center;">
<b>Congratulations, now your ESROCOS installation is ready to be used!</b>
</p>

-->

## Questions, issues and support
For support related to ESROCOS please contact esrocos_support@gmv.com