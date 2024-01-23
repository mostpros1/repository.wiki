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

We are building a web chat application using AWS Amplify and AWS AppSync GraphQL. The chat should be able to send messages to other users and provide a contact list of all your contacts within Mostpros. We achieve this by building an AppSync GraphQL API where the GraphQL schemas specify which information is stored and which are sent. We also create a button somewhere in Mostpros (probably in the job list contact button). This button connects to the person you want to chat with and creates a new channel (id).

### Important things to know before starting to work on Web Chat

* You Know how to use React TS: https://www.typescriptlang.org/docs/handbook/react.html
* You Know how to use Amplify: https://docs.amplify.aws/
* You have read in (API) GraphQL and you know what it does: https://docs.amplify.aws/react/build-a-backend/graphqlapi/
* You have read in example chat docs (this the docs i have used to make the web chat): https://dev.to/codebeast/build-a-multi-user-chat-app-with-aws-amplify-3915

## Code Preview

In here i am going to explain in detail what the functions and GraphQL functions do and how to make them.

### GraphQL schema

GraphQl Schema is a important amplify tool that we are using to make a Api for the chat.
So to create a GraphQL schema you have to go web/amplify/backend/api/schema.graphql, in there you find a model that defines the value's you gonna use to send data to the appsync/database and back into the chat. so what we have in our model is:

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

if you want to add new rules or new a additions in the chat, then you have to make new value's in the graphql. if you have added a new value into the graphql schema you have to push amplify and accept all the overwritings within the graphql for everything to update `amplify push`. If the folder graphql web/src/graphql isn't there, addad or updated, you can fire this command `amplify codegen` (typescript) in the terminal to update/add graphql.

Within the graphql are some components that we are using to make/update/store chat messages. you can use these components by simply importing it into the file where the chat stands.
little description what these componments do:
* mutations:
   creates a message with information provide by the chat
   docs: https://docs.amplify.aws/javascript/build-a-backend/graphqlapi/mutate-data/
* queries:
  Query reads and filters information (graphql schema) and filters them to send the data to the chat
  https://docs.amplify.aws/javascript/build-a-backend/graphqlapi/query-data/
* subscriptions:
  Subscriptions is a GraphQL feature that allows the server to send data to its clients when a specific event happens. For example, you can subscribe to 
  an event when a new record is created, updated, or deleted through the API. You can enable real-time data integration in your app with a subscription.
  https://docs.amplify.aws/javascript/build-a-backend/graphqlapi/subscribe-data/

Well this is what we have in our Graphql schema. if need more information about this topic visit the amplify docs.

### Functions in Chat

in this part i'll be discussing about the few important functions within my chat. Most of the functions are not hard to read if you have a good basic understandment of javascript or i do not know why you are here, anyway let's start.

AWS withAuthenticator.
withAuthenticator is a function from aws that gives the chat an registration check or form. so if you haven't already logged in Mostpros you'll be unable to view the chat and been given a registration form to login and use the chat, this way nobody can get into the chat without registration. This function stands at the end of the code by the export (it's literally one word but a important function).

Handlers.
In the code i have multiple handlers functions that do variations small things to the chat
So in the code we have:
* handleSendMessage, this is the main important handler that fetches value's and id's out of GraphQL query and display them in the chat.
* 

