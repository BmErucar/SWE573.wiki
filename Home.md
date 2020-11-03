Welcome to the SWE573 wiki!

In general, we'll be following the Git Feature Branch Workflow: https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow

The only permanent branches are master and develop. For each Story, a new branch needs to be created with the Story/APT-XYZ naming convention, where APT-XYZ is the Jira issue key for the Story. Similarly, smaller branches for the Tasks within the Stories could be created using a similar pattern; that is, Task/APT-XYZ, to be merged into its parent Story branch. The created branches should only be merged back to master via a pull request. Once a pull request is reviewed and approved, the corresponding branch will be merged into develop and deleted. Based on our release schedule, certain states aggregating the commits from the corresponding set of Stories will be merged back into the master branch and tagged with a release number, as depicted above. Each commit in these two permanent branches shall be stable and deployable.  


https://ibb.co/qj6Frww
