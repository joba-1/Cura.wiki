# Welcome to the Cura on openSUSE Wiki!

Disclaimer: I moved this page to the [Ultimaker repository](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source-on-openSUSE) where it probably will be more current.

## Motivation
Currently the published app images 3.4 and latest 3.5 do not work with my printer.
It seems like a communication issue between cura's usbserial code and marlin 1.1.9.
There are intermittent pauses right before and during prints that ruin them as described in [Issue 3994](https://github.com/Ultimaker/Cura/issues/3994)

To find and fix the issue, I need the dev version of cura running on my openSUSE linux.

There is a [description for Ubuntu](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source-on-Ubuntu), that I used as template.

## Prerequisites
I have not used a vanilla openSUSE system as a start, so this list may not be complete.
* openSUSE Leap 15 (I tried 43.2, but it does not have python module PyQt5==5.10 which cura lists as required)
* Typical C++ development tools like gcc, autotools, cmake, make, git and probably more that I always have installed anyways.
* Python 3.something? (I have 3.6.5)

This should get you most of it installed

```
sudo zypper install gcc autoconf cmake make git python3
```

## More specific prerequisites from my command history

```
sudo zypper in python3-scipy python3-pip python3-zeroconf
sudo pip3 install pyserial PyQt5==5.10 shapely numpy-stl
```
numpy-stl is optional, but increases performance

## The build process
### Empty work directory
```
mkdir cura
cd cura
```

### libCharon
not sure about this one...
```
git clone https://github.com/Ultimaker/libCharon
cd libCharon/
sudo python3 setup.py install
cd ..
```

### sipc
```
wget https://sourceforge.net/projects/pyqt/files/sip/sip-4.19.13/sip-4.19.13.tar.gz
tar xzvf sip-4.19.13.tar.gz 
cd sip-4.19.13
python3 configure.py
make
sudo make install
cd ..
# not sure this is in addition or the same as above...
sudo pip3 install sip
```

### protobuf
```
git clone https://github.com/google/protobuf.git
cd protobuf/
# if you want to see the available branches you could checkout: git branch -a | cat
git checkout 3.6.x
# the Ubuntu way with cmake did not work at all for me, the method documented with protobuf did:
./autogen.sh
./configure
make -j4
sudo make install
sudo ldconfig
cd ..
```

### libArcus
I needed to use install prefix /usr, since the standard /usr/local is not searched for libraries.
Not doing this made CuraEngine fail to start which can be noticed only in debug messages during app start.
A symptom is, that slicing wont start - or end for that matter - although gui says it is running.
```
git clone https://github.com/Ultimaker/libArcus.git
cd libArcus/
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make -j4
sudo make install
# I think this is not required...
# sudo ln -s /usr/local/lib/python3/site-packages/Arcus.so /usr/local/lib/python3.6/site-packages/Arcus.so
cd ..
```

### CuraEngine
```
git clone https://github.com/Ultimaker/CuraEngine.git
cd CuraEngine/
mkdir build && cd build
cmake .. 
make -j4
sudo make install
cd ..
```

### Savitar
not mentioned in the Ubuntu wiki page!?
```
git clone https://github.com/Ultimaker/libSavitar.git
cd libSavitar/
mkdir build && cd build
cmake ..
make
sudo make install
```

### Uranium
```
git clone https://github.com/Ultimaker/Uranium.git
```

### fdm_materials
```
git clone https://github.com/Ultimaker/fdm_materials.git
```

### Cura
my fork, so I can easily commit changes later. To simply run it the origin works just as well
```
git clone git@github.com:joba-1/Cura.git
cd Cura
ln -s /usr/local/bin/CuraEngine .
ln -s ../fdm_materials fdm_materials

```
 
### Start the app
and finally...
```
PYTHONPATH=$PWD/../Uranium:$PYTHONPATH python3 cura_app.py
```

### Configuration of the app
The appImage seems to have some things preconfigured, it looked a bit different than this source version.
* I had to start the app twice to have some working directories and config files.
* I had to setup my Anycubic Kossel Pulley as deltaBot or Kossel Pro printer with other geometry and nozzle, as usual...
* There were no materials configured. I had to import them all from the fdm_materials directory.
* A screen size of 1600x900 is too small. Would be nice to have a display space saving theme. How?
* more?
