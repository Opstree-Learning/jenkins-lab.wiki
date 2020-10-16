## Manage Project

In this lab we will explore how we can manage Project in Jenkins :

- Create a Freestyle Jenkins project with a continuous execution every 5 minutes.
- Modify the above Jenkins project to get any latest committed code in the last 5 minutes.
- Create a downstream maven project that will build the artifact and saves the artifact. Make sure that it uses the code checked out from the parent job.
- Create a downstream project that will cleanup the workspace.
- Ensure that none of these 3 projects can have more than 10 execution and that also a maximum of 5 days.
- Modify the first project to take a branch name as the name so that an end-user can run the project for a specific branch. 
