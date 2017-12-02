# Overview
This page will document the overall release strategy for the Providence Geeks website as well as the various release procedures for each service.

### General Practices
- DONT commit sensitive information to GitHub!!!  Use [environment variables](https://12factor.net/config)
- Use [semver](http://semver.org/) as the versioning strategy
- In a micro-services architecture, the idea is to allow all services to deploy independently of each other and so release schedules may differ
 based on the velocity of a given piece of work.  A good rule of thumb is to code to a contract, and don't break that without clearly communitcating to impacted consumers.
 e.g. an API service changing its response body in a way the frontend may not anticipate.

### Helpful Links:
- http://www.pvdgeeks.org (production)
- http://stage.pvdgeeks.org (staging)
- https://circleci.com/gh/ProvidenceGeeks (CI / CD)

**Notes:**
- While there is staging environment, at present this only affords a preliminary staging area for UI code (website-frontend).  As far as Lambda and API services,
there is only one environment, production.
- Currently, only **website-frontend** has a develop branch, which continuously deploys to staging
- API Gateway has two deployments, stage and production.  Use staging when introduce new API endpoints for stage, before making them public in production
- Don't dilly dally when restarting an API project, as the service will be unavailable it is started up again

## Procedure
Although each workflow will vary slightly, in general they will share a lot of common steps.  However, it made sense to give each service its own section
just to make things as straightforward as possible.

### General Overview
In general,
If multiple services need to go out, and having made sure everything checks out on stage, proceed in this order:
1.  Release Lambda
1.  Release API
1.  Release Frontend

### Frontend
This section covers the release procedure for [website-frontend](https://github.com/ProvidenceGeeks/website-frontend/releases), the client-side UI service.

#### Steps
1. Merge all changes into `master` branch (ideally as a PR from `develop`)
1. Bump the version in _package.json_ to the release version
1. Tag the release - `git tag -a x.y.z -m "tagging x.y.z release of website-frontend"`
1. Commit changes and push the tag to GitHub `git commit package.json -m "bumping to next release version" && git push origin --tags`
1. CircleCI will automatically deploy a new version of the changes to production
1. Create [Release Notes](https://github.com/ProvidenceGeeks/website-frontend/releases) and share with internal team for testing
1. Announce release of the new UI to the **#general** channel of the PVD Geeks Slack channel

### API
This section covers the release procedure for API projects, such as:
- [website-api-events](https://github.com/ProvidenceGeeks/website-api-events)
- [website-api-posts](https://github.com/ProvidenceGeeks/website-api-posts)

#### Steps
1. From the **master** branch, pull all change `git pull origin master`
1. Test everything is working `./mvn clean install package`
1. Bump _pom.xml_ to the version desired
1. Commit changes and push the tag to GitHub `git commit pom.xml -m "bumping to next release version"
1. Tag the release - `git tag -a x.y.z -m "tagging x.y.z release of website-api-<name>"`
1. Push the version bump and tag `git push origin master --tags`
1. Create Release Notes in the project's GitHub repo
1. Copy the changes up the instance `scp -vi ~/path/to/geeks.pem ./target/website-api-events-x.y.z.jar ec2-user@xx.xxx.xxx.xx:/home/ec2-user/uploads`
1. Log into the box `ssh -i ~/path/to/geeks.pem ec2-user@xx.xxx.xxx.xx`
1. Stop the current process by finding the PID and killing it `ps aux | grep java` then `kill -9 PID`
1. Start a screen session (to persist the server) `screen -S website-api-{name}`
1. Start the server `java -jar website-api-{name}-x.y.z.jar`
1. Test the healthcheck endpoint `curl http://xx.xxx.xxx.xx:8080/healthcheck`
1. Test API endpoints `curl http://xx.xxx.xxx.xx:8080/api/{name}`

### Lambda
This section covers the release procedure for Lambda projects.
- [website-lambda-events](https://github.com/ProvidenceGeeks/website-lambda-meetup)
- [website-lambda-posts](https://github.com/ProvidenceGeeks/website-lambda-wordpress)

#### Steps
1. From the **master** branch, pull all change `git pull origin master`
1. Test everything is working `yarn run lint && yarn run fetch`
1. Bump the version in _package.json_ to the release version
1. Commit changes `git commit package.json -m "bumping to next release version"
1. Tag the release - `git tag -a x.y.z -m "tagging x.y.z release of website-lambda-<name>"`
 and push the tag to GitHub  && git push origin --tags`
1. Create Release Notes in the project's GitHub repo
1. Log into the AWS Console and open the S3 dashboard
1. Find the correct `.zip` file for the Lambda in the `lambda.pvdgeeks.org` bucket and get the URL
1. Got to the Lambda dashboard and update the correct Lambda by uploading from zip
1. Click "Save and Test" and make sure everything works (data is saved to the correct bucket in `data.pvdgeeks.org`