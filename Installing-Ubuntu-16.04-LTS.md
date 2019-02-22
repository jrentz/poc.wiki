## Ubuntu 16.04 LTS Server Installation

Download the installation image from <A HREF="http://releases.ubuntu.com/16.04/ubuntu-16.04.5-server-amd64.iso">HERE</A>

Burn to CD-ROM or mount the ISO to your favorite virtual machine (VMware, virtualbox, etc) and boot from the image.

A basic GUI will present itself with several questions such as language, your name, etc.  The install takes only a few minutes.

If you are installing on a bare-metal server and need more detailed instructions, checkout the official tutorial [HERE](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server-1604#0)

Now you have an Ubuntu server to test from.  There are a few minor changes to make to ensure your server is usable.

Comment out the reference to the CD in the /etc/apt/sources.list file

```sh
$ sudo sed -i 's/deb cdrom/#deb cdrom/' /etc/apt/sources.list
```
Now update apt-get and install the following packages to allow handling of keys and start an ssh server:

```sh
$ sudo apt-get update
$ sudo apt-get -y install apt-transport-https ca-certificates curl gnupg-agent software-properties-common openssh-server
$
```

You now have an Ubuntu server to test on that you can ssh into and install secure keys for repos as needed.  

Why not install Docker next!  Click [HERE](https://github.com/jrentz/poc/wiki/Installing-Docker-Docker-Compose-on-Ubuntu-16.04-LTS) for instructions.