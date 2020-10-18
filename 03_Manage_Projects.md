## Manage Project

In this lab we will explore how we can manage Project in Jenkins :

- Create a Freestyle Jenkins project with a continuous execution every 5 minutes.
- Modify the above Jenkins project to get any latest committed code in the last 5 minutes.
- Create a downstream maven project that will build the artifact and saves the artifact. Make sure that it uses the code checked out from the parent job.
- Create a downstream project that will clean up the workspace.
- Ensure that none of these 3 projects can have more than 10 execution and that also a maximum of 5 days.
- Modify the first project to take a branch name as the name so that an end-user can run the project for a specific branch. 

### Freestyle Job which will execute at every 5 min

- Go to Jenkins main page and click on the "New Item" at the left-hand bar of Jenkins

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-options.png)

- Click on the "Freestyle Job" and give a name to the Jenkins job

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-job-name.png)

- Go under the "Source Code Management" and select the Git option and provide the repository URL of the worked repo.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-source-code-management.png)

- Then go to the "Build Triggers" section and select the "Build periodically" option and provide the cron expression for every 5 minutes

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-periodically.png)

- Then save and run the job by clicking on the "Build Now" option.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-now.png)

- Once the job is built click on the blue ball which is along with the build-id.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-console-output-ball.png)

- Also, you can wait for 5 minutes and see if the job is triggered by itself or not.

### Jenkins Job modification to run only when a new commit is made

- Go to the configure option of the Jenkins job

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-now.png)

- Disable the "Build periodically" option first.

- Then go to the "Build Triggers" section and select the "Poll SCM" option and provide the cron expression for every 5 minutes

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-poll-scm.png)

- Save the job and go to the forked repo. Add a blank line in the README.md file and wait if the job gets triggered by itself or not.
