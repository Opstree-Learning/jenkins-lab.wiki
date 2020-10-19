## Agents

In this lab we will explore how we can add & configure agent:

- Add a node to your controller Jenkins master via SSH agent.
- Ensure that at any point in time only 1 job can be executed on this slave.
- Create a Jenkins Job that should read print the name of Agent on which that job is executing.
- Ensure that if Jenkins's job would be run between 9 am-6 pm then only it should be executed on the newly added node, else on the master node.
- Add another EC2 agent that should create a server when a Jenkins job needs to be executed.
 
