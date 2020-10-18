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

- After that, create a new job with the name <team_name>-maven-project and click on the Freestyle project job type

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-maven-project-freestyle.png)

- In the "General" click on the "Advanced" section

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-general-advances.png)

- After that enable the check on "Custom Workspace" and provide the path of your workspace like:-

```
/tmp/<team_name>
```

- Go to the Build Section of the job and select the Execute shell.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-step.png)

- Paste the snippet in Execute Shell block

```shell
cd SampleJavaWebApp; mvn clean package
```

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-execute-shell.png)

- Go to the previous job "<team_name>-checkout" and click on Configure. Then go the "Post-Build Actions" and click on "Build other projects".

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-post-build-action.png)

- Provide the name of the Maven Jenkins project like - <team_name>-maven-project. Then save and run the job

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-post-build-job.png)


### Workspace Cleanup Downstream Job

- Create a new job with the name <team_name>-workspace-cleanup and click on the freestyle project job type

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-workspace-cleanup-job.png)

- Go to the "Post-build Actions" and add a post-build action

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

### Build History Changes

- Go and configure the all jobs "<team_name>-checkout", "<team_name>-maven-project" and "<team_name>-workspace-cleanup" and under the "General Section" click on the "Discard old builds" 

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-discard-old-build.png)

### Branch as a Parameter modifications

- Go and configure the <team_name>-checkout job and under the "General Section" click on the "This project is parameterised".

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-paramaters.png)

- Click on "Git Parameter" and provide the name "BRANCH_NAME" and parameter type "Branch" and Default value "master"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-git-parameter.png)

- Click on the "Build with Parameters" and then you will see all the branches present in the repo.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-build-with-parms-branch.png)
