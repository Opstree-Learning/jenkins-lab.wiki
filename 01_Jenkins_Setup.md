## Jenkins Setup

In this lab we will explore 2 ways of installing Jenkins:
- Install Jenkins using apt package manager.
- Uninstall Jenkins.
- Install Jenkins using docker.

### Installation on Linux(Debian) System

First, add the repository

```shell
wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
```

Then add the key

```shell
sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
```

Update the repositories

```shell
sudo apt update
```

Install the Jenkins

```shell
sudo apt install jenkins
```

Start the Jenkins service

```shell
sudo systemctl start jenkins
```

Access the service on http://<server_ip>:8080

### Removing Jenkins from Linux(Debian) System

```shell
sudo apt-get remove jenkins
```
