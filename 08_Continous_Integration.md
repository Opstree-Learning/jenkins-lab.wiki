## Continous Integration

In this lab we will explore how we can implement Continuous Integration using Jenkins:

- Add a downstream Jenkins job that will perform code coverage analysis.
- Add a downstream Jenkins job that will perform generate the artifact.
- If any of the steps fail a Slack and Email notification should be sent

## Adding a Downstream Job for Code Coverage Analysis

- First we have to install "cobertura" plugin into the system.

- Create a freestyle Job name with "Code Coverage" and add your forked Github repo under the SCM section.

![](https://github.com/Opstree-Learning/jenkins-lab/raw/master/screenshots/jenkins-code-checkout.png)

- Add this section in "Execute Shell"

```shell
cd SampleJavaWebApp; mvn cobertura:cobertura
```

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-coverage-execute-shell.png)

- In "Post-build Actions" and select "Publish Cobertura Coverage Report"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-coverage-report-trigger.png)

- You will see a report like this

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-coverage-report.png)

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects and add "Code Coverage" as a project

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-checkout-coverage.png)

### Downstream project for Generating Artifact

- Create a freestyle Job name with "Artifact Generation" and add your forked Github repo under the SCM section.

![](https://github.com/Opstree-Learning/jenkins-lab/raw/master/screenshots/jenkins-code-checkout.png)

- Add this section in "Execute Shell"

```shell
cd SampleJavaWebApp; mvn clean package
```

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-artifact-execute-shell.png)

- In "Post-build Actions" and select "Archive the Artifacts"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-artifact-archive.png)

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects and add "Artifact Generation" as a project

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-artifact-post-build.png)

### Notification

Follow the notification steps from Code Quality Lab

