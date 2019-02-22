## Installing Docker and Docker-compose on your Ubuntu 16.04 LTS server

Installation is pretty easy and assumes you have already setup a base Ubuntu 16.04 LTS server.  If you need help setting up a server check out the instructions [HERE](https://github.com/jrentz/poc/wiki/Installing-Ubuntu-16.04-LTS).

Open a terminal or ssh into your server and run the following to install Docker and Docker-compose:

Install the docker repo key:

```sh
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Now add the repo to apt:

```sh
$ sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
> $(lsb_release -cs) \
> stable"
```

Update apt to get the new repo info:

```sh
$ sudo apt-get update
```
Now install the needed docker packages:

```sh
$ sudo apt-get -y install docker-ce docker-ce-cli containerd.io docker-compose
```

Once installed you can verify it is running:

```sh
$ systemctl status docker
● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: e
   Active: active (running) since Thu 2019-02-21 18:13:09 PST; 13s ago
     Docs: https://docs.docker.com
 Main PID: 14032 (dockerd)
   CGroup: /system.slice/docker.service
           └─14032 /usr/bin/dockerd -H fd://

 ....
```

Now create your first Docker container.  It should download the hello-world image, run and exit.

```sh
$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
1b930d010525: Pull complete
Digest: sha256:2557e3c07ed1e38f26e389462d03ed943586f744621577a99efb77324b0fe535
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

$
```
Your good to go!  Click [HERE](https://docs.docker.com/) to read the official documentation.