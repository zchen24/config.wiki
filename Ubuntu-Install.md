### Basic
```sh
sudo apt-get install qtcreator emacs23 gnome-do libraw1394-dev git subversion terminator
```


### Advanced


### Driver
**RTL8188CUS**  
This is a USB wifi chip from RTL. 

**Ubuntu 12.04**  
```sh
# download official driver 

# change mod
chmod +x xxxxinstall

# install
sudo ./xxxxinstall
```

**Ubuntu 14.04**
```sh
sudo apt-get install git build-essential linux-headers-generic dkms
git clone https://github.com/dz0ny/rt8192cu.git --depth 1
cd rt8192cu
sudo make dkms
```

How to update
```sh
# 3.13.x. is current kernel version
dkms autoinstall -k 3.13.x.xxxx
```

Reference:  
https://github.com/dz0ny/rt8192cu  
https://wiki.archlinux.org/index.php/Dynamic_Kernel_Module_Support

## Elementary Luna 

* Install elementary-tweak
  * http://elementaryos.org/answers/install-elementary-tweak-1
* Change doc Position  
  * http://www.unixmen.com/change-plank-dock-position-elementary-os-luna/   


