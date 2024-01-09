## Step 1: Cloning the repository

You can do this in two ways: via command line or using the GitHub Desktop app.

*Using command line:*

`git clone https://github.com/mostpros1/repository`

*Using the GitHub Desktop app* (download [here](https://desktop.github.com/) if you don't have it):

Begin by navigating to `File > Clone` in the GitHub Desktop app as shown in the screenshot below.

![GitHub Desktop Clone](https://github.com/mostpros1/repository/assets/55273830/0412d9b6-b533-4df1-92b8-40d24eeeac22)

You have two options:

1. Choose `mostpros1/repository`.
   
   ![Select Repository](https://github.com/mostpros1/repository/assets/55273830/7e14dc41-6614-4cb8-97f7-49c01f7e3725)

2. Alternatively, switch to the URL tab and paste this link: `https://github.com/mostpros1/repository`.
   
   ![URL Tab](https://github.com/mostpros1/repository/assets/55273830/9f5e487f-4542-4efd-bc93-0671c93ae41e)

Choose a local path for your repository (ensure the folder is empty) and click 'Clone.'

## Step 2: Installing dependencies

Navigate to the 'app' file in the repo, open a terminal, and type:

`npm i`  

Alternatively, you can do this in a terminal within your text editor, ensuring it's in the right folder.

**Step 3: Setting up the backend**

## Step 3: Setting up the backend

Our backend is managed with AWS Amplify. Follow these instructions:

1. Assuming you're in the base folder for the repository, navigate to the correct folder by running `cd app`.
2. Place the backend files on your system by executing:

```amplify pull --appId d2j290dx5bs7ht --envName staging```

3. This command will prompt you to fill in some inputs:

- Choose your default editor: Select `None`.
- Choose the type of app you're building: `Javascript`.
- What type of Javascript framework are you using: `react-native`.
- Source directory path: `/app`.
- Distribution Directory Path: Leave this as is.
- Build Command: Leave this as is.
- Start Command: Leave this as is.
- Do you plan on modifying this backend: Yes.

Your project should be set up. Check out the [Learning the Work Environment](https://github.com/mostpros1/repository/wiki/Learning-the-work-environment) page for more information!