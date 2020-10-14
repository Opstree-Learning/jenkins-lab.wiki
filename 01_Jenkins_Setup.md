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

### Installing Jenkins using Docker

If you haven't installed the docker yet, you can install it by:-

```shell
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

```shell
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

```shell
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Once docker is installed we can create a Jenkins container

```shell
docker run --name jenkins-training -p 8080:8080 -p 50000:50000 -v /var/jenkins_home jenkins
```

**Note:- 50000 port is for JNLP connection**
