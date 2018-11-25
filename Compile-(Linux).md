# Tip: Development build

If you just want to run RoR without any hassle then have a look at the development builds: https://forum.rigsofrods.org/development-discussion/1342-ror-development-builds-windows-linux.html

# Introduction

Rigs of Rods is very complex and is built on top of many components to provide its features. This results in a long list of dependencies. Most dependencies can usually be found in the software repositories of your distribution but some have to be compiled by hand. Fear not! While this may look overwhelming at first it is actually very easy if you follow these steps closely. <br>

***Note:*** Some dependencies are marked as optional. You can compile and run Rigs of Rods without them. However, we greatly recommend to install them. Chances are you want to use the features they provide sooner or later. Since the developers always compile with all dependencies it is also possible that building without the optional dependencies results in compiler errors. If you want to be on the safe side you should install them, which usually takes only very little time.



# Dependencies of Rigs of Rods
### Library and Software versions required to compile Rigs of Rods

Core requirements:
* C/C++ compiler with support for C++11 (e.g. gcc >= 4.8)
* rapidjson: >= 1.1.0
* cmake: >= 3.0
* curl
* libssl
* libgtk 2.0
* mygui: >= 3.2.2
* ogre: 1.8.x or 1.9.x
* OIS: 1.3
* openal-soft (any version should work, crashes with 1.15.x)
* wxWidgets >= 2.6
* nvidia-cg-toolkit - required for Cg shader effect. Works with every GPU regardless of vendor. Not libre software. Requires Ogre to be compiled by hand.

Optional but recommended:
* AngelScript: 2.31.2 (if building without Angelscript you have to modify resources/particles/water.particle and remove "affector FireExtinguisher {effectiveness 	1}" )
* socketw: >= 1.0.0

# Installing required packages usually found in repositories

### Ubuntu, Debian, Linux Mint and derivatives


``` bash
sudo apt-get -q install build-essential git cmake ninja-build pkg-config \
libfreetype6-dev libfreeimage-dev libzzip-dev libois-dev \
libgl1-mesa-dev libglu1-mesa-dev libopenal-dev  \
libx11-dev libxt-dev libxaw7-dev libxrandr-dev \
libssl-dev libcurl4-openssl-dev libgtk2.0-dev libwxgtk3.0-dev \
nvidia-cg-toolkit
```
### Fedora and derivatives

**dnf** became the default tool for installing software in Fedora 23. Try substituting **yum** in earlier releases. If you don*t want to be prompted to confirm package installation, then add the ***-y*** flag immediately after **dnf**
``` bash
# Roughly the equivalent of Ubuntu*s build-essential
sudo dnf install make automake gcc gcc-c++ kernel-devel doxygen RedHat-rpm-config
# Everything else
sudo dnf install git cmake pkgconfig ninja-build \
freetype-devel freeimage-devel zziplib-devel ois-devel \
mesa-libGL-devel mesa-libGLU-devel openal-soft-devel  \
libX11-devel libXt-devel libXaw-devel libXrandr-devel \
openssl-devel libcurl-devel gtk2-devel wxGTK3-devel
```

The Nvidia CG toolkit is obsolete and now no longer in the Fedora repositories.  However, you can download an RPM for RedHat Linux, which should also be OK with Fedora from the [Nvidia CG Toolkit webpage](https://developer.nvidia.com/cg-toolkit-download).

# Building Rigs of Rods

Download the source code:
``` bash
cd ~/
git clone --recursive https://github.com/RigsOfRods/rigs-of-rods.git
cd rigs-of-rods
```

# Installing the dependencies

If you use Ubunutu 16.04 remove conan
```sudo apt-get remove conan```

and download latest version which you can download here: https://conan.io/downloads.html

First, setup Conan with ```conan user```

After that, you have to add the ror-dependencies and bincrafters-public remote to Conan:
``` bash
conan remote add ror-dependencies https://api.bintray.com/conan/anotherfoxguy/ror-dependencies
conan remote add bincrafters-public-conan https://api.bintray.com/conan/bincrafters/public-conan
```

Finally, you can install the dependencies with Conan
``` bash
conan install --build=missing .
```
NOTE: If Conan is unable to find pre-built dependencies for your system, it will automatically start building them.

# Configuring your build

Before you can compile the code you have to configure your build by running cmake. cmake automatically detects what platform you are using, finds the dependencies, sets up the flags for the compiler accordingly etc..

If you use ubuntu 16.04 remove old cmake and install latest version from https://cmake.org/download/
after extracting 

```sudo mv cmake-3.13.0-rc3-Linux-x86_64 /opt/```

```sudo ln -s /opt/cmake-3.13.0-rc3-Linux-x86_64/bin/* /usr/local/bin```

``` bash
cmake -GNinja .
```

# Building the source code

To start building simply run:
``` bash
ninja
```

If the build completed without any errors, you have to build the zip_and_copy_resources target in order to copy the resources required for running RoR.
``` bash
ninja zip_and_copy_resources
```

Thats it! You finally built Rigs of Rods. If you never ran Rigs of Rods before you need to run RoRConfig at least once before RoR. RoRConfig sets up the directory for configuration and other files.

# Updating existing sources  

If you already got the sources and just want to update, follow the steps below:
``` bash
cd rigs-of-rods
git pull

rm -f CMakeCache.txt
find . -name CmakeFiles -exec rm -rf {} \;
conan install --build=missing  -u .
cmake -GNinja .

ninja
ninja zip_and_copy_resources
```
The use of **find** will give warnings about the directories no longer existing&mdash;that*s a side effect of using **find** to remove directories and can be ignored.


# If you want to make official release here is a quick quide

`git clone https://github.com/RigsOfRods/ror-dependencies.git`

 after that 

`git checkout upgrade-to-ogre-1.11`

and after that 

`cmake -DCMAKE_BUILD_TYPE=Release ./`

`make -j32` where j32 is number of cores that you have +1

and then 

git clone https://github.com/RigsOfRods/rigs-of-rods.git

cd 

`cmake -DCMAKE_PREFIX_PATH=~/ror-dependencies/Dependencies_Linux/ -DCMAKE_BUILD_TYPE=Release ./`

`make -j32`

`make zip_and_copy_resources`