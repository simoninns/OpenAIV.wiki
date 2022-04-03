# Supported operating system

Open-AIV is designed for (and tested on) Ubuntu 21.04 LTS.  It may be possible to compile and run OpenAIV in other environments however this is not supported nor tested by the project.  For first-time users it is *highly* recommended that you install the recommended environment; if a bare-metal installation is not available, you can use tools such as virtualbox to install OpenAIV in a virtual machine.

# System requirements

Minimum requirements are an i5 with 8Gb RAM and 512Gb of hard-drive. 

# Pre-installation

Before attempting to install OpenAIV ensure you have a sane (preferably fresh) Ubuntu installation that is up to date.  Use the following commands to ensure you have the latest software packages:

`sudo apt update; sudo apt upgrade`

# Installation

To install OpenAIV enter the following commands into a command terminal in the order shown (you will need root access to the machine via the sudo command to perform the installation):

`sudo apt install libqt5charts5-dev qtmultimedia5-dev`

`mkdir ~/github`

`cd ~/github`

`git clone https://github.com/simoninns/OpenAIV`

`cd ~/github/OpenAIV/OpenAIV-National`

`make -j8` (where `8` is the number CPUs/cores you want to use)

`sudo make install`
