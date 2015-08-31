Champaign is deployed on a single-container Docker environment on AWS Elastic Beanstalk. The deploy is very simple to set up, using a Dockerrun.aws.json file, which currently looks like this:

```json
{
  "AWSEBDockerrunVersion": "1",
  "Authentication": {}, 
  "Image": {
    "Name": "soutech/champaign_web"
  },
  "Ports": [
    {
      "ContainerPort": "3000"
    }
  ],
  "Volumes": [],
  "Logging": "/myapp/log"
}
```
AWS builds the image from a public Docker Hub repository. We're an open source project, so authentication is not required. The image location is specified under the name of the image, which points to the repository. If you want to deploy a specific version, you will need to add the tag of the image you wish to deploy. The container exposes port 3000, and there are no volumes right now, but volumes need to be passed an empty array or it'll iterate over nil.

If you're doing a fresh deploy, you'll need to configure a RDS database to your single container instance. It'll prompt you for this when you create the environment. You will need to set the following environment variables in your Elastic Beanstalk environment:
```
SECRET_KEY_BASE 
OMNIAUTH_CLIENT_SECRET
OMNIAUTH_CLIENT_ID
DEVISE_SECRET_KEY
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
RAILS_ENV = 'production'
```
If you'll want to take advantage of migrations, you will also need a file in an `.ebextensions` directory that contains your migration script for EB application container. For this, I recommend you have a look at our `.ebextensions` directory and the `deploy.sh` script in the root of the project. Watching the video linked on the bottom should also help.

If you want to push messages to a queue on Amazon Simple Queue Service, you'll also need the environment variable `SQS_QUEUE_URL`. If you wish to carry messages between Champaign and ActionKit, you should associate an SQS queue with your Champaign Elastic Beanstalk environment, and also deploy the [champaign-actionkit-processor](https://github.com/SumOfUs/champaign-ak-processor) as a worker tier on Elastic Beanstalk. The worker needs the following env vars: 
```
RDS_PORT
SECRET_KEY_BASE     
SQS_QUEUE
RAILS_ENV = production
AWS_REGION
DEVISE_SECRET_KEY
RDS_DB_NAME
RDS_USERNAME
AWS_SECRET_ACCESS_KEY
RDS_PASSWORD
AWS_ACCESS_KEY_ID
RDS_HOSTNAME
```

Debugging Docker on Elastic Beanstalk is a little annoying. The way I did it was to create the environment, then debug locally, using the [Elastic Beanstalk Command Line Interface](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html). Running `eb init` with an already existing environment will allow you to select that environment for local debugging. `eb local run` will start a local Beanstalk environment for you to debug. `Docker ps` will expose containers you can issue commands to, and these include the Beanstalk environments. You can bash into your local Beanstalk container similarly to any other local container: `Docker exec CONTAINER_ID BASH_COMMAND`. For example, `Docker exec 7afba86252aa wget localhost:3000`. You will have to open a new tab in your terminal to do this. Note that for the EB CLI, you will need to set environment variables locally using `eb local setenv`.

For more information, there are two videos - one on our [AWS EB deploy that goes through CircleCI](https://www.youtube.com/watch?v=mAeGxWXy8UI) and one on [basic debugging of CircleCI and Elastic Beanstalk](https://www.youtube.com/watch?v=lMK1nVn3k1Y). And if you have any questions, please get in touch!