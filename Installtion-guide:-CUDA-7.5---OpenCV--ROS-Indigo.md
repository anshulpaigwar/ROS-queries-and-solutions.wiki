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

** Environment Variables: **
As part of the CUDA environment, you should add the following in the .bashrc file of your home folder.

````
export CUDA_HOME=/usr/local/cuda-7.5 
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64 
 
PATH=${CUDA_HOME}/bin:${PATH} 
export PATH
````
To add this to .bashrc use: `$ gedit ~/.bashrc`

** Test your cuda installation: **
Now you can copy the SDK samples into your home directory, and build a test sample.
````
$ mkdir ~/cuda_samples
$ cp -a ~/usr/local/cuda-7.5/samples/. ~/cuda_samples
$ cd ~/cuda_samples/1_Utilities/deviceQuery
$ make
$ ./deviceQuery
````
If everything is fine device characteristics should be displayed. 