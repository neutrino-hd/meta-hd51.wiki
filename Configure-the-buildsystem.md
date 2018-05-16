This shows how to setup the buildsystem for the "Opticum AX HD51 4K UHD" Settop Box  


* Install needed packages for Ubuntu

`sudo apt-get install git make gcc g++ diffstat texinfo chrpath libsdl-dev gawk subversion gcj-jre`

* Create a folder for the buildsystem inside your home folder

`mkdir ~/yocto`

* Clone poky project into the buildsystem folder

`cd ~/yocto`

`git clone -b sumo git://git.yoctoproject.org/poky`

* Clone meta layers for neutrino, kodi and hd51 into the poky folder

`cd poky`

`git clone -b sumo-release https://github.com/neutrino-hd/meta-hd51.git`

`git clone -b sumo-release https://github.com/neutrino-hd/meta-neutrino.git`

`git clone https://github.com/neutrino-hd/meta-kodi.git`

* Set the config example to an export variable

to build a neutrino image:
`export TEMPLATECONF=meta-hd51/example_neutrino`

or

to build a kodi image:
`export TEMPLATECONF=meta-hd51/example_kodi`

* Create the folder "build-hd51" using a shellscript (the script jumps automatically into the build folder)

`. ./oe-init-build-env build-hd51-neutrino`

or

`. ./oe-init-build-env build-hd51-kodi`

* Adjust the config for your needs 

`gedit conf/local.conf`

* After that you can build the image with

`bitbake neutrino-image`

Finally the image can be found in tmp/deploy/images/hd51