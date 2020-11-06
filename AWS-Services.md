# Lambda
There are a number of lambda functions used in the backend.

They can all be found in the [Lambda Console](https://eu-central-1.console.aws.amazon.com/lambda/home?region=eu-central-1#/functions)

## createFormDefinitionLambda

Used for the external API to create FormDefinitions. (See API)

## getLastImageLambda

Used for the external API to get the last answers for each user for the current FormDefinition. (See API)

## pushLastAnswersLambda

Pushes updated user answers to external source. Event-driven and runs each time a user updates their answers.

## getAnswersForUserFormLambda

Returns a cleaned list of all answers for a given UserForm. Used by other functions.

# API Gateway
[API Gateway](https://eu-central-1.console.aws.amazon.com/apigateway/main/apis?region=eu-central-1) is the service that exposes external APIs (See API).

## User's guide

The current API is called `k-guiExternalApi. Click it to see the different options.

### Resources

To create a new resource...

### API keys

To create a new API key, click Usage Plans. Click an existing plan or create a new one. 

If creating a new one, make sure to add a valid API stage. 

Choose "API Keys" > "Create API Key and add to Usage Plan"