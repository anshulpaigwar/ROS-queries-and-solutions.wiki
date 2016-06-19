Verify You Have a CUDA-Capable GPU:
````
lspci | grep -i nvidia
````
If you do not see any settings, update the PCI hardware database that Linux maintains by entering update-pciids (generally found in /sbin) at the command line and rerun the previous lspci command.

If your graphics card is from NVIDIA and it is listed in [http://developer.nvidia.com/cuda-gpus](http://developer.nvidia.com/cuda-gpus), your GPU is CUDA-capable.

### Easy way:

The easiest method is to visit the [CUDA Downloads](https://developer.nvidia.com/cuda-downloads) webpage and download the deb (network) file that matches your Ubuntu. Installing from it is as easy as:
````
$ sudo apt-get install build-essential
$ cd Downloads
$ sudo dpkg -i cuda-repo-ubuntu1404_7.5-18_amd64.deb
$ sudo apt-get update
$ sudo apt-get install cuda
````
Reboot the system.

**Environment Variables:**
As part of the CUDA environment, you should add the following in the .bashrc file of your home folder.

````
export CUDA_HOME=/usr/local/cuda-7.5 
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64 
 
PATH=${CUDA_HOME}/bin:${PATH} 
export PATH
````
To add this to .bashrc use: `$ gedit ~/.bashrc`

**Test your cuda installation:**
Now you can copy the SDK samples into your home directory, and build a test sample.
````
$ mkdir ~/cuda_samples
$ cp -a ~/usr/local/cuda-7.5/samples/. ~/cuda_samples
$ cd ~/cuda_samples/1_Utilities/deviceQuery
$ make
$ ./deviceQuery
````
If you are lucky enough and everything is fine device characteristics should be displayed.
 ***
Other not so lucky people like me would have to face following problems:

1. Some people might face a **Login Loop** problem: You start Ubuntu and you get the graphical login, but it is being displayed at an extremely low resolution (like 640x480 for example). You login, you see the desktop for a second, something fails and you are thrown back to the graphical login screen.

2. For the people having **Nvidia Geforce Graphics cards with Optimus technology** above stuffs may not work and would get error that no cuda capable device are found on running `./deviceQuery`.

The problem is that installation through `.deb` debian file is not supported so you must install using `.run` file. A detailed description about the process can be found at following links:

[link-1](https://codeyarns.com/2015/09/25/how-to-install-cuda-7-5-on-ubuntu/), [link-2](http://askubuntu.com/questions/451672/installing-and-testing-cuda-in-ubuntu-14-04), [link-3](https://devtalk.nvidia.com/default/topic/755994/-quot-no-cuda-capable-device-is-detected-quot-with-cuda-gpu-attached/).

You must remove all the nvidia drivers and cuda and Xorg files completely:
````
$ sudo apt-get remove --auto-remove nvidia-cuda-toolkit
$ sudo apt-get purge --auto-remove nvidia-cuda-toolkit
$ sudo apt-get remove --purge nvidia-*
$ sudo rm /etc/X11/xorg.conf
````
Visit the [CUDA Downloads](https://developer.nvidia.com/cuda-downloads) web page and download the runfile (local) installation file.

*Now take the photo of following commands or open this web page in another device so that you could refer them.*

In order to install from .run file we must kill X process i.e we have to shut GUI. Hit CTL+ALT+F1 to drop to the physical terminal and log in.
````
$ cd Downloads
$ sudo service lightdm stop
$ sudo killall Xorg
$ chmod +x cuda_7.5.18_linux.run
$ sudo sh cuda_7.5.18_linux.run
````
Now just follow all the command instructions. and choose to install Nvidia drivers and cuda both. For people using both integrated graphics card and Nvidia graphics card **Make sure you choose not to install opengl libraries.**

test if the drivers are working by going to your sample directory `cd /usr/local/cuda/samples` and coppy them to your local directories. follow all the process described above to test cuda installation. Run `./deviceQuery` device characteristics should now be dispalyed. **cheer up!**

Start the GUI
''''
sudo service lightdm start
''''
Setup Environment variables as described above.


