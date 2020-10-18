## Manage Jenkins

In this lab we will explore how we can update Jenkins settings to better utilize Jenkins:
- Your Jenkins setup should have your team name at top “Team XXXXXXXXX”.
- It should be capable to execute 5 tasks at a time
- You should be able to access Jenkins via a domain name i.e “<team>.salesforce.com:8080”
- Put a restriction in your Jenkins setup that a project can only be created with a convention that a team name should be prefixed (<team>.)
- Enable Maven & Java support in your Jenkins setup 

### Configuring the team name in Jenkins

- Go to Manage Jenkins > Manage Plugins and install the plugin called [Simple Theme](https://plugins.jenkins.io/simple-theme-plugin/).

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/simple-theme.png)

- Once the plugin is installed, go to the Manage Jenkins > Configure System > Themes and paste this CSS, and change "Tony Stark" with the theme name.

```css
.logo:after {
    content: 'Tony Stark';
    font-weight: bold;
    font-size: 40px;
    font-family:"Brush Script MT", cursive;
    margin-left: 200px;
    margin-right: 12px;
    color: Aqua;
    line-height: 40px;
}
```

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/theme-css.png)

- Save and reload the page

Once the pages is reloaded let's validate that changes have been made or not

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/custom-name.png)

### Configure Jenkins with Domain Name

- Go to Manage Jenkins > Configure System > Jenkins Location and add the domain name on which you want to access the Jenkins

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-url.png)

- Add the domain entry in /etc/host file

```shell
sudo echo <your_jenkins_ip> <team>.salesforce.com >> /etc/hosts
```

Validate the jenkins by opening with http://<team>.salesforce.com:8080 in your browser

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-url2.png)

### Restricting Jenkins with convention

- Go to Manage Jenkins > Configure System > Restrict project naming and give the pattern like this

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/restrict-naming.png)

Validate the configuration changes by creating a project

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/project-name-validation.png)

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/project-name-validation2.png)

### Enabled Maven and Java Support

- Go to Manage Jenkins > Global Tool Configuration > JDK

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jdk.png)

- Enter the username and password for the oracle account

- Go to Manage Jenkins > Global Tool Configuration > Maven

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/maven.png)
