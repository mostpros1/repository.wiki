# Documentation on Web Chat.

## Stacks and resources I am using here:

* React Ts
* AWS Amplify
* AppSync GraphQL API
* Amazon DynamoDB

## Brief description of what we are going to create

We are building a web chat application using AWS Amplify and AWS AppSync GraphQL. The chat should be able to send messages to other users and provide a contact list of all your contacts within Mostpros. We achieve this by building an AppSync GraphQL API where the GraphQL schemas specify which information is stored and sent. We also create a button somewhere in Mostpros (probably in the job list contact button). This button connects to the person you want to chat with and creates a new channel (id).