# Documentation on Web Chat.

## Contents
1. Introduction
 *  Stacks and resources I am using here
 *  Brief description of what we are going to create
 *  Important things to know before starting to work on Web Chat
2. Code Preview
 * GrahpQL schema

## Introduction

### Stacks and resources I am using here:

* React Ts
* AWS Amplify
* AppSync GraphQL API
* Amazon DynamoDB

### Brief description of what we are going to create

We are building a web chat application using AWS Amplify and AWS AppSync GraphQL. The chat should be able to send messages to other users and provide a contact list of all your contacts within Mostpros. We achieve this by building an AppSync GraphQL API where the GraphQL schemas specify which information is stored and sent. We also create a button somewhere in Mostpros (probably in the job list contact button). This button connects to the person you want to chat with and creates a new channel (id).

### Important things to know before starting to work on Web Chat

* You Know how to use React TS: https://www.typescriptlang.org/docs/handbook/react.html
* You Know how to use Amplify: https://docs.amplify.aws/
* You have read in (API) GraphQL and you know what it does: https://docs.amplify.aws/react/build-a-backend/graphqlapi/
* You have read in example chat docs (this the docs i have used to make the web chat): https://dev.to/codebeast/build-a-multi-user-chat-app-with-aws-amplify-3915

## Code Preview

In here i am going to explain in detail what functions and GraphQL does and how to make them.

### GrahpQL schema
