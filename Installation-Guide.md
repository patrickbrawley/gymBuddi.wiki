# HOW TO INSTALL OUR GUI

The gymBuddi team are still working on developing our video processing code however we have released our GUI so feel free to take a look. Don't forget to follow us on social media to stay up to date on the projects progress!

## Prerequisites

**OpenCV** is required to to run our project. This simple [tutorial](https://qengineering.eu/install-opencv-4.5-on-raspberry-64-os.html) from Qengineering is recommend. This can take a while to install so try and be patient!

**Qt** Is also required for our GUI. Please follow these simple steps to install Qt

Install the QT5 and Qwt Development Packages type the following commands into your Raspberry Pi terminal.

<code>apt-get install qtdeclarative5-dev-tools
apt-get install libqwt-qt5-dev</code>

Thats all the prerequisites required! You're now ready to build your Personal Workout Companion!

## To Build, type these commands into your terminal.

<code> git clone https://github.com/patrickbrawley/gymBuddi.git
cd /gymBuddi/code/GUI-3 
cmake .
make

## To Run type this command into your terminal.
<code>./gymBuddi

## You're now ready to get your Gainz!!! Your screen should now look like this, hopefully with better looking people on the camera window!

<div align="center">
   <img src=https://github.com/patrickbrawley/gymBuddi/blob/main/Images/sexyboys.jpg alt="hardware" width="600" div align=center />
</div>
<br>

