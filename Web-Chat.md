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

GraphQl Schema is a important amplify tool that we are using to make a Api for the chat.
So to create a GrahpQL schema you have to go web/amplify/backend/api/schema.graphql, in there you find a model that defines the value's you gonna use to send data to the appsync/database and back in to the chat. so what we have in our model is:

`type Chat @model @auth(rules: [{allow: public}]) {`
  `id: ID!`
  `text: String!`
  `email: String!`
  `members: [String!]!`
  `sortKey: String!`
`}`

* Id. that is the custom generated id for the chat
* text. is the message in the chat
* email. is the user in chat
* members. are all the people registered in a channel
* sortKey. is the channel id that defines the unigue channel

if you want to add new rules or new additions that need to be updated, saved in database and shown in the chat by the api. then you have to make new value's in the graphql. if have added a new value in the graphql schema you have to push it to amplify and accept al the overwritings within the graphql for everything to update `amplify push`. If the folder graphql web/src/graphql isn't added or updated, you can fire this command `amplify codegen` in the terminal to update/add graphql.

Within the graphql are the componments that we are using to make/update/store chat mesagges. you can use this componments by simple importing it into the file where the chat stands.
little description what these componments do:
* mutations:
   creates a message with information provide by the chat
   docs: https://docs.amplify.aws/javascript/build-a-backend/graphqlapi/mutate-data/
* queries:
  
* subscriptions:


