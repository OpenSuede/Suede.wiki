# Contributor DIY Dev Server

All contributors are encouraged to run their code against their own development server before submission. Contributors have multiple options in the way that they can set this up. Since the client code is javascript and html, one could simply run it from their local host computer. This will cause the client code to attempt a connection to a server. It is recommended that the server code be loaded onto a virtual machine for testing. The client code should contain a config file, this config file can be modified to point to the ip address of the virtual machine. If the config file is modified, please prevent your custom configuration from getting committed to the repo.  One way of doing this is by using `git update-index --assume-unchanged <file>`. This can always be undone using `git update-index --no-assume-unchanged <file>`

## VM configuration
The following are some steps demonstrating a simple method of setting up a personal virtual development server. Some of these choices are just my personal preference.
* install oracle virtual box with default settings
* download ubuntu 14 server iso from http://releases.ubuntu.com/14.04.2/ just make sure you get server not desktop. (You can either download 32 bit or 64 bit ubuntu server. 64 bit should work on most modern hardware unless you are running a pc that has a processor that does not support hardware visualization in which you should download the 32 bit version if you are unsure.)
* in virtualbox, create a new machine. ( I named mine "Suede Dev Server" and set it as linux 64-bit (or 32 bit if that's what you downloaded)
* in the settings, change network settings to attached to: bridged adapter and select your network card
* I typically give it 1GB of memory to work with and a VHD drive.
* Boot the image and mount the downloaded ubuntu iso
* install ubuntu with default settings
* give it a hostname of something like DevSuedeServer
* create a non-encrypted volume (we may want to experiment with encrypted in the future)
* don't enable automatic updates
* don't auto install any services
* install ssh by entering `sudo apt-get install openssh-server`
* Change the following file, but select your own addresses and settings that are appropriate for your home network.
in `/etc/network/interfaces` change 
```
iface eth0 inet dhcp
```
to
```
iface eth0 inet static
    address 192.168.1.202
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 192.168.1.1
```
* finally reboot machine with `sudo reboot`

When you setup the client config file, that it matches the static ip address chosen for the server. 

The server application needs to be started and it should then be listening for incoming requests.

### Install Additional dependencies 
We may use docker in future but for now we can install dependencies manually
for establishing websocket connections we need to use the crypto suite from openssl
```sudo apt-get install libssl-dev```