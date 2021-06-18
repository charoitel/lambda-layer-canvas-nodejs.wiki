# Develop using local tool

Like what you do when creating new Node.js application, first you may execute the following command in your target directory for your application.

```bash
npm init
```
Once your application is setup and ready, you may have to simulate AWS Lambda environment in your application. According to [AWS Lambda documentation](https://docs.aws.amazon.com/lambda/latest/dg/configuration-layers.html) for each Lambda runtime including the Node.js runtime, "the PATH variable includes specific folders in the /opt directory. If you define the same folder structure in your layer .zip file archive, your function code can access the layer content without the need to specify the path."

You may follow the following steps to enable the AWS Lambda environment simulation in your local environment.

1. Create and go to ```/opt/nodejs``` directory
2. In ```/opt/nodejs``` directory execute ```npm install canvas``` command
3. Go back to the target directory of your application
4. Execute ```npm install /opt/nodejs/node_modules/canvas``` command

The ```canvas``` dependency is added into your ```package.json``` with the specific path in ```/opt/nodejs``` directory.

```json
"dependencies": {
    "canvas": "file:/opt/nodejs/node_modules/canvas"
  }
```

Your application is now ready to use the canvas layer when running on AWS Lambda environment. In order to run your application on AWS Lambda, you may have to deploy it using .zip file archives, please check [AWS Lambda documentation](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-package.html#gettingstarted-package-zip) for details.
