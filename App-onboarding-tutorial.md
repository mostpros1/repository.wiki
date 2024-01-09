# App on-boarding guide 

prerequisites:

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)

## Getting started
### First lets get the project set up on your computer!
**Step 1: Cloning the repository**
You can do this in two ways, one is using command line and the other is using the github desktop app
Using command line:

`git clone https://github.com/mostpros1/repository`

and you should be set for this step

Using the github desktop app(download [here](https://desktop.github.com/) if you do not have it):

You start by going to File > Clone in github desktop as seen in the screenshot

![image](https://github.com/mostpros1/repository/assets/55273830/0412d9b6-b533-4df1-92b8-40d24eeeac22)

One method is selecting mostpros1/repository

![image](https://github.com/mostpros1/repository/assets/55273830/7e14dc41-6614-4cb8-97f7-49c01f7e3725)

Another method is switching to the URL tab and copy and pasting this: https://github.com/mostpros1/repository in there like this

![image](https://github.com/mostpros1/repository/assets/55273830/9f5e487f-4542-4efd-bc93-0671c93ae41e)

After that you choose a local path for where you want your repo to be(Make sure the folder where your repo goes is empty) and press clone.

**Step 2: Installing dependencies**

Navigate to the app file in the repo and open a terminal and type: 

`npm i`  

(you can also do this in a terminal inside of your text editor just make sure your terminal is opened in the right folder)

**Step 3: Setting up the backend**

Our backend is managed with AWS Amplify. To get the backend up and running on your system, follow these instructions:

1. Assuming you are currently in the base folder for the repository, navigate to the correct folder by running `cd app`
2. Put the backend files on your system by running the following command
```amplify pull --appId d2j290dx5bs7ht --envName staging```
3. Running step 2's command will prompt you to fill in some inputs:

- Choose your default editor: Select `None`.
- Choose the type of app that you're building: `Javascript`.
- What type of Javascript framework are you using: `react-native`
- Source directory path: `/app`
- Distribution Directory Path: Leave this as is.
- Build Command: Leave this as is.
- Start Command: Leave this as is.
- Do you plan on modifying this backend: Yes

Now you should have your project set up