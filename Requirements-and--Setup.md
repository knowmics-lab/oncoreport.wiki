**OncoReport** is a cross-platform application backed by a customized docker image to minimize the dependencies. The supported operating systems are:

* Windows Professional
* macOS
* Linux


# System Requirements 

**Internet Connection**: internet connection is needed only for the setup process and the download of cosmic database and reference genomes. After the installation has been completed no connection is required.

For WGS analysis:
* Processor 8 core processor
* RAM 64GB 
* Hard Drive 1Tb


For WES analysis:
* Processor ?
* RAM 32GB 
* Hard Drive 500GB

For custom panel?

# Installation on Windows Professional

* Install Docker Desktop in your computer by downloading the installer at this link [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows/). When prompted, ensure to enable the Hyper-V Windows Features or WSL2 (available only for Windows 10 2004 or later). For Windows 10, WSL2 option is suggested.
* Now that Docker Desktop is running, you can install OncoReport by downloading...

# Installation on macOS

* First check [Docker Desktop system requirements](https://docs.docker.com/desktop/mac/install/).
* Install Docker Desktop in your computer by downloading the installer at this link [Docker Desktop for mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac/) and following the instructions.
* Now that Docker Desktop is running, download OncoReport...

# Installation on Linux

* First install Docker in your computer by following the procedure for your linux distribution.
* Add your user account to the docker group. In most distribution you can get your username with the whoami command, and add it to the docker group using the following command:

`foo@bar:~$ sudo usermod -aG docker YOUR_USER_NAME`

* After adding your user account to docker group, you will need to log out and log in to activate the changes.
* Download the OncoReport package most suited for your distribution from ...



