## Overview
This wiki space will cover the high-level architecture for the Providence Geeks website project, covering both the frontend and backend architecture.

## Infrastructure
The Providence Geeks website will be hosted by [Amazon Web Services](https://aws.amazon.com/) (AWS), utilizing a number of its most popular and practical services to manage the application's operations.

### AWS Services
* [Route 53](https://aws.amazon.com/route53/) - Managed Domain Name System (DNS) and hosted zone service
* [CloudFront](https://aws.amazon.com/cloudfront/) - Content Delivery Network (CDN) service
* [Simple Storage Service (S3)](https://aws.amazon.com/s3/) - object (file) storage primarily for hosting the frontend, leveraging S3's [capabilities to act as a webhost](http://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)
* [API Gateway](https://aws.amazon.com/api-gateway/) - Service to manage "entry points" / endpoint to the backend API
* [Elastic Cloud Compute (EC2)](https://aws.amazon.com/ec2/) - Virtualized servers in the cloud that can scale as needed

### Network Diagram
![Network Diagram](https://i.imgur.com/4FXnjPi.png)

### Development Environment
The development environment will comprise of two principal services, [GitHub](https://github.com/) and [CircleCI](https://circleci.com/)

#### GitHub
GitHub (the site you're on right now!) has many beneficial services in addition to code hosting that can be used for project management and facilitation of collaboration and contributions.  Issue Tracker, Wiki, Release Notes and code reviews are just a few of the key features the Providence Geeks website will use.  More details will be available in each project's Contributing Guidelines.  For an overview of some of the GitHub features that will be used, check out this [deck](https://drive.google.com/file/d/0B1BL9JdkrgT8SkwwS1B5OUYwNU0/view?usp=sharing)!

#### CircleCI
Continuous Integration (CI) is the practice of continually building a project on each commit or merge into a specific branch (like _master_).  Best practice is to additionally have all code reviews (pull requests) be built using a CI server, that will checkout the PR's branch and run the project's build against it.

CircleCI is a managed CI service that aims to make setting up CI easy.  It allows projects to use YAML file to version control the build configuration including the build environment (Operating System, build runtime, installing dependencies) and the build steps to execute (linting, packaging, unit testing, etc).

### Production Environment

## Frontend Webapp

## Backend API(s)

### External Services
Meetup.com
Wordpress