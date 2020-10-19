## Jenkins Setup

In this lab we will explore installing Jenkins:
- Install Jenkins using the apt package manager.
- Uninstall Jenkins.

**Jenkins has a dependency on Java, please check if it is installed or not. If it is not installed install it by**

```shell
sudo apt install default-jdk
```

### Installation on Linux(Debian) System

First, add the key for Jenkins

```shell
 wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
```

Then add the repository to Debian source list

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

You should see the Unlock Jenkins screen, which displays the location of the initial password:

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/unlock-jenkins.png)

In the terminal window, use the cat command to display the password:

```shell
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

The next screen presents the option of installing suggested plugins or selecting specific plugins:

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/customize_jenkins_screen_two.png)

We’ll click the Install suggested plugins option, which will immediately begin the installation process:

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins_plugin_install_two.png)

## Installing Maven

Maven needs to be installed for further tasks

```shell
sudo apt install maven
```

## Advanced/Optional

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
