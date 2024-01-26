# Mostpros

## Introduction
Welcome to the Mostpros Wiki! This document serves as the central repository for all information related to the Mostpros codebase. Here, we maintain detailed documentation, installation guides, usage examples, and more to help both new and existing team members work effectively with the project.

## Table of Contents
- [Introduction](#introduction)
- [Getting Started](#getting-started)
  - [Installation](#installation)

## Getting Started

### Installation
# Repository - Mostpros Project

## Purpose

This repository contains the code for the Mostpros project. The following instructions will guide you through setting up and running the project locally.

## Prerequisites

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)

## Installation

### Clone the Repository

To get the code onto your machine, run the following commands:

```
git clone [https://github.com/mostpros1/repository.git]
cd repository
```

### Backend Setup

Our backend is managed with AWS Amplify. To get the backend up and running on your system, follow these instructions:

- First: `npm install -g @aws-amplify/cli`
- Second: `amplify -v` returns the version number if the install is correct e.g.: `12.10.1`

**Hint: before the below, ask for credentials of AWS first to leadership of MostPros**

**Hint: the pull command goes as follows:**

```amplify pull --appId d2j290dx5bs7ht --envName staging```

You may also use the shortened version `amplify pull` if you have already pulled the amplify backend on your system.
Note: During amplify pull the files arrive at `/web`, and not as expected in `/web/src`. Update this manual or move the relevant files in the right directory. 

#### For web developers:



1. Assuming you are currently in the base folder for the repository, navigate to the correct folder by running `cd web`.
2. Put the backend files on your system by running the pull command listed above.
3. Running step 2's command will prompt you to fill in some inputs:

- Choose your default editor: Select `None`.
- Choose the type of app that you're building: `Javascript`.
- What type of Javascript framework are you using: `react`
- Source directory path: `/web`
- Distribution Directory Path: `dist`
- Build Command: Leave this as is.
- Start Command: Leave this as is.
- Do you plan on modifying this backend: Yes

#### For app developers:

1. Assuming you are currently in the base folder for the repository, navigate to the correct folder by running `cd app`.
2. Put the backend files on your system by running the pull command listed above.
3. Running that command will prompt you to fill in some inputs:

- Choose your default editor: Select `None`.
- Choose the type of app that you're building: `Javascript`.
- What type of Javascript framework are you using: `react-native`
- Source directory path: `/app`
- Distribution Directory Path: Leave this as is.
- Build Command: Leave this as is.
- Start Command: Leave this as is.
- Do you plan on modifying this backend: Yes

## Getting Started

### Start the application

Navigate to the appropriate directory and install the necessary packages:

If you're working on the web app:
```
cd ./web
npm install
```

If you're working on the mobile app:
```
cd ./App
npm install
```


To start the frontend locally:

```
npm run dev
```

To start the app locally:

1. Download Expo (Go) [on the Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent&pcampaignid=web_share) or [on the App Store](https://apps.apple.com/us/app/expo-go/id982107779)
2. Run the following command and scan the QR code that pops up in the terminal using the Expo (Go) app:
```
npm start
```

You should now have everything set up locally. Open your browser and navigate to http://localhost:5173 (or the relevant port if it differs), to view the frontend of the application.

