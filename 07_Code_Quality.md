## Code Quality

In this lab we will explore how we can implement Continuous Integration using Jenkins:

- Create a Jenkins job that will kick start the CI process if a commit is made.
- Add a downstream Jenkins job that will perform code stability analysis.
- Add a downstream Jenkins job that will perform code quality analysis.
- If any of the steps fails a Slack and Email notification should be sent.
- Also enable quality check reporting in Jenkins & Sonarqube
