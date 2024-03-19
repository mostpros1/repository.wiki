## Version Control
For version control we use Git. You can find the official tutorial [here](https://git-scm.com/docs/gittutorial), and install it [here](https://git-scm.com/downloads).

## Before you start

![CI_CD](https://github.com/mostpros1/repository/assets/70891159/d03c3891-eb8d-4ed6-9e29-d4c1ead5d627)

You are required to fetch before you may push to a branch. Running `git pull` is the most common and effective way of doing so.

## Switching to the right branch
`git status`

```cmd
> git status
On branch acceptance
Your branch is up to date with 'origin/acceptance'.

nothing to commit, working tree clean
```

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

## Describe the pull request

### Related Issue
Please link to the issue that this pull request is related to (#100 for example). If there is no related issue, please explain why this change is necessary.

### Proposed Changes
Please provide a detailed description of the changes you're proposing with this pull request. Include any specific changes to the code, new files, or changes to existing files.

### Mentions
Mention the person or team responsible for reviewing the proposed changes (@Bekoo023). This notifies them that their review is needed.

### Additional Information
Include any additional information or context that might be necessary for understanding the pull request.