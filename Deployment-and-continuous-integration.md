Champaign is deployed on [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/).
We have continuous delivery set up through [CircleCI](https://circleci.com/gh/SumOfUs/Champaign). We have three different environments - `feature/testing` `staging` and `production`. 
* Use the [feature environment](https://testing.sumofus.org/pages) to deploy work that you want to demo to campaigners from a feature branch. 
  * Any branch with a name beginning with the word 'feature' will deploy here. 
  * This environment doesn't have all the infrastructure and monitoring in place (e.g. no log aggregation or NewRelic integration and no CloudFront distribution).
* The [staging environment](https://action-staging.sumofus.org/pages) has the exact same infrastructure as production. 
  * Use it as final QA before cutting a release and to test infrastructure changes before replicating them on production. 
  * The `development` branch will deploy here.
* `master` branch deploys automatically to [production](https://actions.sumofus.org/pages)
  * The production environment is an auto scaling environment with a minimum of two instances behind a load balancer
  * Assets for production and for staging are served from [CloudFront](https://aws.amazon.com/cloudfront/).

You can look at the CI setup in the `.circleci/` directory. You'll find the different jobs in `.circleci/config.yml` and the two deploy scripts in `deploy.sh` and `deploy_testing.sh`. 

In order to debug production issues, you will want to set up your Elastic Beanstalk command line tool. Install the [AWS cli tool](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [set up your ssh keys](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb3-ssh.html) - you can find what you need on LastPass.  