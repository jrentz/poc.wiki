# POC Evalution

### Description

This project is to meet the requirements provided for the purpose of evaluating ones ability to utilized different technologies to achieve the following outcome:

> "Deploy a simple app that outputs the list of employees that are Male which birth date is 1965-02-01 and the hire date is greater than 1990-01-01 ordered by the Full Name of the employee.
You will have to use Ubuntu 16.04 LTS as starting base and the solution needs to have the following items:

> * NGINX web server
> * Any programming language (PHP/Python/Perl/Whatever).
> * MySQL server
> * Configuration Management tool for configuring server (You can use Saltstack/Ansible/Puppet/Chef, is allowed to use modules/formulas/cookbooks from others so you don't reinvent the wheel but please don't do copy&paste solutions or use things like PuPHPet).

>The needed DBs are available at [1]. You can use either Docker or Vagrant (Docker is a plus which doesn't mean it is a requirement).
>We need this to be hosted in GitHub so we can just checkout the repository and test it on our side."

>[1] [https://github.com/datacharmer/test_db](https://github.com/datacharmer/test_db)

### Details of POC

The approach I decided to take to reach this goal was to setup a three server development environment in order to use multiple technologies, some of which represent first exposure to me, such as SaltStack.  In the past I have used Redhat Satellite but can already see the advantages of a central management system such as SaltStack to quickly maintain a large network of servers.

The structure of the development environment is as follows:

![Layout](https://raw.githubusercontent.com/jrentz/poc/master/documentation/Layout.png)

The host server will spin-up the three containers using docker-compose.  A private network will be created between the three servers, however, port 80 of one container (The webserver) will be mapped to port 42000 of the Host server.  Port 3306 will be exposed to the internal private network on the other container (The database server).  An environment variable is passed to each container as part of the build so it can be referenced later to identify the role of the container.

The containers are built with the SaltStack software installed and ready.  

With the containers built and running, you can now log into the SaltStack Master.  The final software installation and configurations are done to both the webserver and the database server from the Salt Master.  In theory this could also be automated from the initial stack build of the containers, but has been separated into a second step so as to demonstrate the use of SaltStack to configure the minions.

### Prerequisites

* A starting base OS of Ubuntu 16.04 LTS [ Click [HERE](https://github.com/jrentz/poc/wiki/Installing-Ubuntu-16.04-LTS) for installation instructions ]
* Docker version 18.09.2 and Docker-compose 1.8.0 [ Click [HERE](https://github.com/jrentz/poc/wiki/Installing-Docker-Docker-Compose-on-Ubuntu-16.04-LTS) for installation instructions ]
* Git [ Installed by default ]
* Public internet connection

### Installation

From a Host server running Ubuntu 16.04 LTS with Docker, Docker-compose, and Git already installed, follow the step-by-step instructions below:

Clone the build repository

```sh
$ git clone https://github.com/jrentz/poc.git
$ cd ./poc/build
```

Build the SaltStack master, webserver and database server containers.


```sh
~/poc/build$ sudo ./build.sh

```

Now start the servers

```sh
~/poc/build$ cd ../scripts
~/poc/scripts$ sudo ./start.sh

```
Log into the SaltStack master server

```sh
~/poc/scripts$ sudo ./login_master.sh
:/#  echo $HOSTNAME
salt-master
:/#
```

From the SaltStack master, run the build script to finalize the install

```sh
:/# cd poc/saltmaster
:~/poc/saltmaster# ./BuildServers.sh
```

This will take some time to complete.

When the build script is complete, you can point your browser to port 42000 of the host server to view a webpage displaying the results requested.

The url would be something like: http://IP_OF_HOST:42000/

### Scripts

Other scripts in the ./scripts directory
```sh
~/poc/scripts$ sudo ./stop.sh      [ Stop the servers ]
~/poc/scripts$ sudo ./login_db.sh  [ Login to the database server ]
~/poc/scripts$ sudo ./login_web.sh [ Login to the webserver ]
```

### Final Notes

This was built in a development environment and as such some configurations are more open than they should be for a production environment.

In a production environment any clear-text protocols should be encrypted.  Salt/Minion configurations should use key exchanges and salt master should not accept connections from just any host.  MySQL should be locked down and very restrictive in access.  And of course, passwords should never be present in any configuration file and should be changed as part of a post-install.  Given these containers have been setup in a development setting and are on a private network between containers, this represents a proof-of-concept exercise.

### Contact

Writer: Jason Rentz

email: [jason@switchdatatech.com](mailto:jason@switchdatatech.com)