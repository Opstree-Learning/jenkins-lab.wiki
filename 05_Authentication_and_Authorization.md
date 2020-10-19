## Authentication and Authorization

In this lab we will explore how authentication and authorization work in Jenkins:

- Create users for all the members of your group.
- Create 2 groups of dev and DevOps and assign people to each group.
- Ensure that DevOps group people will have complete access to the Jenkins server.
- Ensure that dev group people are only allowed to run the jobs.
- Create a job to which one member of the dev group should have edit access. 

### Pre-requisites 

- We have to install the "Role-based Authorization Strategy" plugin in Jenkins. Go to Manage Jenkins > Manage Plugins and click on the available tab.

![](https://github.com/Opstree-Learning/jenkins-lab/raw/master/screenshots/jenkins-plugin-available.png)

- Search for role-strategy and install it without restart

- Once the installation is done, restart Jenkins by URL

http://your_jenkins_url:8080/restart

### Create User in Jenkins

- Go to Manage Jenkins > Manage Users and click on "Create User" and fill out the values

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-user-creation.png)

- Do similar steps for creating other users of your team

### Creating Groups in Jenkins and assigning people to Group

- Go to Manage Jenkins > Configure Global Security and go to the Authorization section and select "Role-Based Strategy"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-role-based-auth.png)

- Go to Manage Jenkins > Manage and Assign Roles > Manage Roles and create role for dev and then save the config

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-dev-role.png)

- Similarly, add the role for "devops"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-dev-role.png)

### Giving Access to Dev And DevOps group to users

- Go to Manage Jenkins > Manage and Assign Roles > Assign Roles and add the users to the roles

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-role-assignment.png)

- Save the configuration

- Try to login with the user and see the changes

### Dev User with Edit Access on Job

- Go to Manage Jenkins > Configure Global Security and go to the Authorization section and select "Project-based Matrix Authorization Strategy"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-project-access.png)

- Create a freestyle job with the name "Role Testing" and while configuring it check "Enable project-based security"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-project-based-dev-user.png)

- Login with Dev user and validate the access

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-project-dev-user-validate.png)

## Advance

### EC2 Agent as slave Jenkins

- We have to install the "ec2" plugin in Jenkins. Go to Manage Jenkins > Manage Plugins and click on the available tab.

![](https://github.com/Opstree-Learning/jenkins-lab/raw/master/screenshots/jenkins-plugin-available.png)

- Search for ec2 and install it without restart

- Once the installation is done, restart Jenkins by URL

http://your_jenkins_url:8080/restart

- Add IAM role to Jenkins EC2 instance for access to AWS

- Import the keypair in the AWS account which we have created above

- Go to Manage Jenkins > Manage, Nodes and Clouds and click on Configure Clouds > Amazon EC2

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-ec2-slave.png)

- Create a freestyle job with the name "Dynamic Slave"

- Go to Build and add step "Execute Shell"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-slave-execute-shell.png)

- Paste this snippet in the "Execute Shell" block

```shell
#!/bin/bash
echo "${NODE_NAME}"
```

- Restrict Jenkins to new cloud slave of EC2, like this

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-ec2-restrict.png)
