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

### Downstream Maven Project

- Go to the configure option of the Jenkins job of existing job "<team_name>-checkout"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-now.png)

- In the "General" click on the "Advanced" section

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-general-advances.png)

- After that enable the check on "Custom Workspace" and provide the path of your workspace like:-

```
/tmp/<team_name>
```

- Then save and run the job by clicking on the "Build Now" option.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-now.png)

- After that, create a new job with the name <team_name>-maven-project and click on the maven project job type

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-maven-project.png)

- Go to the "Build" section and change the values of Root POM to `SampleJavaWebApp/pom.xml` and "Goal and options" to `clean package`

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-maven-goal.png)

- Once these changes are done, click on "Advanced" button and check "Use Custom Workspace" and provide the workspace location `/tmp/<team_name>`.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-maven-custom-workspace.png)

- Go to the previous job "<team_name>-checkout" and click on Configure. Then go the "Post-Build Actions" and click on "Build other projects".

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-post-build-action.png)

- Provide the name of the Maven Jenkins project like - <team_name>-maven-project. Then save and run the job

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-post-build-job.png)


### Workspace Cleanup Downstream Job

- Create a new job with the name <team_name>-workspace-cleanup and click on the freestyle project job type

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-workspace-cleanup-job.png)

- Go to the "Post-build Actions" and add post-build action

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-workspace-cleanup-post-action.png)

- Click on "Delete workspace when build is done"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-workspace-cleanup-action.png)

- In the "General" click on the "Advanced" section

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-general-advances.png)

- After that enable the check on "Custom Workspace" and provide the path of your workspace like:-

```
/tmp/<team_name>
```

- Save the Job

- Once the changes are done go to the "<team_name>-checkout" job and go to the "Post-build Actions" and provide the name of the cleanup job with a comma "<team_name>-workspace-cleanup" and then save the job.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-workspace-cleanup-downstream.png)

- Click on the "Build Now" option of "<team_name>-checkout" job
