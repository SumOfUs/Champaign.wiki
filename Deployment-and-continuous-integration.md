Basic description of all the environments - testing, staging, production
Basic description of deployment and where to look for more (circleci files)
Links to resources on setting up your local AWS EB cli

Champaign is deployed on AWS Elastic Beanstalk.
We have continuous delivery set up through [CircleCI](https://circleci.com/gh/SumOfUs/Champaign). We have three different environments - `feature/testing` `staging` and `production`. 
* Use the [feature environment](https://testing.sumofus.org/pages) to deploy work that you want to demo to campaigners from a feature branch. Any branch with a name beginning with the word 'feature' will deploy here
* The [staging environment](https://action-staging.sumofus.org/pages) has the exact same infrastructure as production. Use it as final QA before cutting a release and to test infrastructure changes before replicating them on production. The `development` branch will deploy here.
* `master` branch deploys automatically to [production](https://actions.sumofus.org/pages). 