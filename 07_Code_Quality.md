## Code Quality

In this lab we will explore how we can implement Continuous Integration using Jenkins:

- Create a Jenkins job that will kick start the CI process if a commit is made
- Add a downstream Jenkins job that will perform code stability analysis
- Add a downstream Jenkins job that will perform code quality analysis
- If any of the steps fail a Slack and Email notification should be sent
- Also enable quality check reporting in Jenkins & Sonarqube

### Jenkins Job with Commit

- Go to Manage-Jenkins-> Manage Plugin and search Github plugin and install without restart

![](https://miro.medium.com/max/700/0*hJs3xncPq6ltul01.jpg)

- Go to your Github forked repo and click on settings and add webhook

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-github-webhook.png)

- Configure the Webhook for Jenkins trigger like this

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-github-webhook-config.png)

- Create a freestyle Job name with "Code Checkout" and add your forked Github repo under the SCM section.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-checkout.png)

- Enable the Github Webhook Trigger

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-github-webhook-trigger.png)

### Code Stability Downstream Job

- Create a freestyle Job name with "Code Stability" and add your forked Github repo under the SCM section.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-checkout.png)

- Add this section in "Execute Shell"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-execute-shell-code-stability.png)

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-stability-post.png)


### Code Quality Downstream Job

- Create a freestyle Job name with "Code Quality" and add your forked Github repo under the SCM section.

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-checkout.png)

- Add this section in "Execute Shell"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-quality-execute-shell.png)

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-code-quality-post.png)

- Go to Manage-Jenkins-> Manage Plugin and search warnings-ng and install without restart

- Configure the "Code Quality" job and go "Post-build Actions" and select "Record compiler warnings and static analysis reports"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-checkstyle-report.png)

### Slack and Email Notification

- Go to the Manage Jenkins > Manage Plugins and install "Email Extended Template" and "Slack Notification" template

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-email-plugin.png)

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-slack-notification.png)

- Go to the Manage Jenkins > Configure System > Extended E-mail Notification and ask the trainer for SMTP details and configure it like this

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-email-config2.png)

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-email-config.png)

- Go to the Manage Jenkins > Configure System > Slack and ask the trainer for slack details and configure it like this

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-slack-config.png)

- Go to "Code Checkout" job and go to post-build action and add "Editable Email Notification"

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-email-trigger.png)

- Also, add Slack Notification in a post-build action

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/jenkins-slack-trigger.png)
