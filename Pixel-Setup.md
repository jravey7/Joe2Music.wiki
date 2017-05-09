# Pixel Setup

This page serves to give installation details of the GUI desktop version of Joe2Music. Steps are given below.

## Install Raspbian Jessie with Pixel

First you need to get <strong> Raspbian Jessie with the Pixel desktop </strong> up and running on your Raspberry Pi (RPi). Here is a link to the image download [Jessie Downloads](https://www.raspberrypi.org/downloads/raspbian/). Unzip the Jessie image download and use [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) or another disk writer tool to write the image to a microSD card. [Use this link if you don't know how to do this.](https://www.cnet.com/how-to/install-raspbian-on-a-raspberry-pi-without-noobs/)

## Setup DHCP Domain Name
Once you've booted to the Pixel desktop on your RPi you should setup up a domain name for connecting to the RPi externally. You could do this with a static IP address, but it's easier and more efficient to use a domain name which will prevent conflicting IP addresses and allow your router to assign your RPi a dynamic IP. It's also easier to remember a name like google or facebook versus a series of 4 numbers.

To change your Domain Name:

1. Open a terminal (ctrl+alt+t). Use nano, or another editor to edit the DHCP configuration. <br>
<tab>`sudo nano /etc/dhcpcd.conf`

2. At the bottom of the file append these two lines:
<br>interface wlan0
<br>hostname Joe2Music
<br><br>
<tab> Save and close the file.

3. Also change the hostname through the RPi configuration settings. In your terminal run the command:
<br> `sudo raspi-config`<br>
Select "2 Hostname" and change the hostname to "Joe2Music". Then select \<Finish\> and reboot.

4. To make sure the hostname is working, try to SSH to your RPi (over WiFi) using: `ssh pi@Joe2Music` <br>
If you are able to gain access to the RPi then it's working.

## Setup Mopidy
Mopidy is the backend tool that we use to connect to Spotify and stream music. You can read about it at <mopidy.com>. You will install various extensions for Mopidy such as mopidy-spotify and mopidy-moped to use Mopidy with Spotify and gain web browser / GUI access to browsing and playing songs.

You can find the setup at <https://docs.mopidy.com/en/latest/installation/debian/> for Debian/Raspbian based OSes. The instructions are also given below for convenience. Open a terminal on your RPi and follow the steps below.

1. Add the archive’s GPG key (all one command):
```
wget -q -O - https://apt.mopidy.com/mopidy.gpg | sudo apt-key add -
```

2. Add the APT repo to your package sources (all one command):
```
sudo wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/jessie.list
```

3. Install Mopidy and all dependencies (two commands):
```
sudo apt-get update
sudo apt-get install mopidy
```

## Install Mopidy extensions
Install the Spotify extension. In a terminal run the command `sudo apt-get install mopidy-spotify` 
<br> <br>
Install the Moped extension. In a terminal run the command `sudo pip install mopidy-moped`. Moped gives you GUI access through a web browser to browse and stream songs from Spotify to your RPi. 
<br><br>
Optional extensions:
<br>
<strong>mopidy-touchscreen</strong> is a GUI extension that you can use on a touchscreen (or non-touchscreen with keyboard and mouse)
<br>
<strong>ncmpcpp</strong> is a text/console based tool for streaming music through Mopidy.

## Configure Mopidy and extensions
A configuration file has already been setup and committed to this git repository. You will need to clone this repo to download it. First you will need to install <strong> git </strong> if it's not already installed. In an RPi terminal run the command `sudo apt-get install git`.<br><br>
Change to the directory where you want to clone the Joe2Music project. The pi user's home directory is fine: `cd /home/pi`. Then run the command: <br>
```
git clone https://github.com/jravey7/Joe2Music.git
```
Then change into the project directory: `cd Joe2Music` and run `ls` to make sure all the files are there. From this directory you can run `./sound_test.sh` to test your speaker output.
<br><br>
Copy `mopidy.conf` from the project directory to where Mopidy looks for it's configuration:
```
sudo cp /home/pi/Joe2Music/mopidy.conf /etc/mopidy/mopidy.conf
```
## Test it all
Run the command `mopidy` in an RPi terminal. Then open up a web browser and go to `http://joe2music.local:6680/moped`. You should now have GUI access to the Mopidy RPi server and be able to stream music through Spotify.

If you can't get the DHCP domain name use `http://<RPI's ip address>:6680/moped`.