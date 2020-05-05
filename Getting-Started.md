# Prerequisites

In order to start to use [lambda-node-canvas](https://github.com/charoitel/lambda-node-canvas) or [cairo-canvas-nodejs](https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:990551184979:applications~cairo-canvas-nodejs) published on [AWS Serverless Application Repository](https://aws.amazon.com/serverless/serverlessrepo), you must have your AWS account with following services available:

* [AWS Serverless Application Repository](https://aws.amazon.com/serverless/serverlessrepo)
* [AWS Lambda](https://aws.amazon.com/lambda)

# Serverless application deployment

Once you have your AWS account ready, there are two ways to deploy [cairo-canvas-nodejs](https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:990551184979:applications~cairo-canvas-nodejs) and make it available in your AWS Lambda console:

* Deploy through AWS Serverless Application Repository
* Deploy through AWS Lambda console

## Deploy through AWS Serverless Application Repository

1. Open https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:990551184979:applications~cairo-canvas-nodejs
2. Click **Deploy** button
3. Login to your AWS account if you haven't login yet
4. Edit **_Application name_** to your preferred application name
5. Click **Deploy** button
6. Deployment is started and in progress
7. Check your AWS Lambda console once the deployment is completed

## Deploy through AWS Lambda console 

1. Login to your AWS account and open your AWS Lambda console
2. Click **Create function** button
3. Select **_Browse serverless app repository_**
4. Input `cairo-canvas-nodejs` into application search box and press _Enter_ key
5. Click on the title of `cairo-canvas-nodejs` application card
6. Edit **_Application name_** to your preferred application name
7. Click **Deploy** button
8. Deployment is started and in progress
9. Check your AWS Lambda console once the deployment is completed

# Test serverless application deployment

Once the serverless application is deployed successfully, open your AWS Lambda console and navigate to your deployed function. Click on **Test** button to test your deployed serverless application.
