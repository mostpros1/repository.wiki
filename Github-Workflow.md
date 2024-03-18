## Version Control
For version control we use Git. You can find the official tutorial [here](https://git-scm.com/docs/gittutorial), and install it [here](https://git-scm.com/downloads).

## Before you start
You are required to fetch before you may push to a branch. Running `git pull` is the most common and effective way of doing so.

## Switching to the right branch
`git status`

```cmd
> git status
On branch acceptance
Your branch is up to date with 'origin/acceptance'.

nothing to commit, working tree clean
```
## Pull requests
> Main & Acceptance Blocked for Push.
> Changes only possible via pull request.
> To resolve the symptom of failed acceptance builds, we will pull from origin the acceptance branch.
> Merge feature branch into acceptance locally.
> CPR Template
> After successful merge, pull.

***


If you are currently not on the right branch, checkout to the correct one and fetch/pull the current changes:

```cmd
> git checkout acceptance
> git pull
```

## Pull request
If you've completed a feature or major task that is ready to be integrated, you may open a pull request.

- Navigate to the pull request page. Here you can open a pull request that will show others that you've finished your work and that it is ready for integration.
![image](https://github.com/mostpros1/repository/assets/70693040/73481509-77c3-4b0c-921e-58fa18697f15)

- Create a new pull request by pressing "New pull request".
![image](https://github.com/mostpros1/repository/assets/70693040/332ffd79-06ad-4c62-a690-a3bdddc1fad3)

While on this next screen make sure that the base branch is set to the correct branch, as this is the branch your work will go to. The compare branch to the right should be set to the branch that houses the changes you've made. Once everything is set up, press the "Create pull request" button.
![image](https://github.com/mostpros1/repository/assets/70693040/c34f7d06-c8b0-41e6-9834-e07afe99be68)

**Note: If the green text above is red instead and reads "Can’t automatically merge.", don't worry. You may still create the pull request, you'll just have to solve merge issues.**

- Describe the pull request.
The title should be the name of the feature or the major change you've made (i.e "Created contact page"). The description should state what the feature is composed of.

![image](https://github.com/domits1/Domits/assets/54837793/67e80e1a-a15b-4b0f-8535-ecd5c056fa03)

- Once you've filled in the information, you can finally create the pull request. From there on out, the Git master will take care of the following steps.









