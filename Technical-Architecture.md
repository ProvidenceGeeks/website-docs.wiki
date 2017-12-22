## Overview
This wiki space will cover the high-level architecture for the Providence Geeks website project, covering both the frontend and backend architectures.

## Infrastructure
The Providence Geeks website will be hosted in [Amazon Web Services](https://aws.amazon.com/) (AWS), utilizing a number of its most popular and practical services to manage the application's overall operations.

### AWS Services
* [Route 53](https://aws.amazon.com/route53/) - Managed Domain Name System (DNS) and hosted zone service, the main entry point into the production environment
* [CloudFront](https://aws.amazon.com/cloudfront/) - Content Delivery Network (CDN) service
* [Simple Storage Service (S3)](https://aws.amazon.com/s3/) - Object (file) storage for hosting the frontend (leveraging S3's [capabilities to act as a webhost](http://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)) and data fetched from external services 
* [API Gateway](https://aws.amazon.com/api-gateway/) - Service to manage "entry points" / endpoints to the backend APIs
* [Elastic Cloud Compute (EC2)](https://aws.amazon.com/ec2/) - Virtualized servers in the cloud that can scale as needed
* [Lambda](https://aws.amazon.com/lambda/) - "Functions" as a service, providing the capability to execute specific code only when needed, without having to provision a server

### Network Diagram
![Network Diagram](https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/pvdgeeks-technical-architecture.png)

### Development Environment
The development environment will comprise of two principal services, [GitHub](https://github.com/) and [CircleCI](https://circleci.com/).

#### GitHub
GitHub (the site you're on right now!) has many beneficial services in addition to code hosting that can be used for project management and facilitating collaboration and contributions.  Issue Tracker, Wiki, Release Notes and code reviews are just a few of the key features the Providence Geeks website will use.  More details will be available in each project's Contributing Guidelines.  For an overview of some of the GitHub features that will be used, check out this [deck](https://drive.google.com/file/d/0B1BL9JdkrgT8SkwwS1B5OUYwNU0/view?usp=sharing)!

#### CircleCI
Continuous Integration (CI) is the practice of continually building a project on each commit or merge into a specific branch (like _master_).  Best practice is to additionally have all code reviews (pull requests) be built using a CI server, that will checkout the PR's branch and run the project's build against it.

CircleCI is a managed CI service that aims to make setting up CI easy.  Projects will use a [YAML](https://en.wikipedia.org/wiki/YAML) file to version control the build configuration including the build environment (Operating System, build runtime, installing dependencies) and the build steps to execute (linting, packaging, unit testing, etc).

CircleCI will also be used to deploy code into S3 and EC2 for continuous delivery.  For more information on this, see the [Release Management](https://github.com/ProvidenceGeeks/website-docs/wiki/Release-Management) documentation.

### Production Environment
Referencing the above network diagram, this is the general flow of data starting from the top
1.  User loads the website domain URL (https://www.pvdgeeks.com)
1.  DNS will route the request to Route 53
1.  Route 53 will forward the request to CloudFront (prod distribution)
1.  CloudFront will route requests one of two ways:
** Requests for static assets will route to a bucket (_www.pvdgeeks.org_) in S3 hosting the static assets deployed from CircleCI
** Requests to _api/*_ will be routed to API Gateway _production_ staging.

#### S3 will be responsible for:
1.  Hosting the frontend web application's built / bundled static assets (HTML, CSS, JS, etc), acting as the origin server for CloudFront
1.  Hosting data pulled out of external services (stored as `.json` files)

#### API Gateway will be responsible for:
1.  Routing specific API Requests to the appropriate micro service (hosted on EC2) based on a route, e.g. _/api/events_

API Gateway is setup with two stages, one for stage environment, and one for production environment.  In this way, new endpoints can be tested in stage before they are made public in production.
#### EC2 will be responsible for:
1.  Serving requests for a given endpoint / domain from API Gateway, e.g. _/api/events_
1.  Fetching the appropriate `.json` file for that domain in S3 and returning it to API Gateway
1.  There will be one EC2 instance for a given domain, e.g. _events_, _blog_, _social_, etc

#### Lambda will be responsible for:
1. Executing on a [cron](https://en.wikipedia.org/wiki/Cron) to fetch latest data from a particular external service's API, e.g. Meetup.com REST API
1. The data will be saved in an S3 bucket, for one of the API services to use as a data store
1. There will be one Lambda per external service

### Staging Environment
Staging will essentially be a second UI / frontend environment running on top of the same production infrastucture and services.  Referencing the network diagram:
1.  User loads the website domain URL (https://stage.pvdgeeks.com)
1.  DNS will route the request to Route 53
1.  Route 53 will forward the request to CloudFront (stage distribution)
1.  CloudFront will route requests one of two ways:
** Requests for static assets will route to a bucket (_stage.pvdgeeks.org_) in S3 hosting the static assets deployed from CircleCI
** Requests to _api/*_ will be routed to API Gateway _stage_ staging.

## Frontend Webapp
The frontend webapp will be a simple static site intended to interact with backend APIs to get data to populate components with data for things like events and blog posts.  For more information of the actual features of the frontend webapp, please see the [Application Design](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design)

* Language: JavaScript (ES2015+)
* Library / Framework: [React](https://facebook.github.io/react/)
* Build Tool: [webpack](webpack.js.org)

## Backend API(s)
The backend API(s) will be responsible for managing access to data needed for client browsers and devices, using a RESTful URL design.  The intent is for clients to interact with these APIs only, instead of having to access external APIs directly, which can be practical from a data aggregation concern, as the backend can manage pulling in data from multiple Meetup groups and return a single, normalized response for clients to consumer.  For more information on the APIs available and how they work and how to use them, please see the [API Specification](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification) docs.

* Language: Java
* Library / Framework: [Spring Boot](https://projects.spring.io/spring-boot/) 
* Build Tool: [Maven](https://maven.apache.org/)

### External Services
External services will be responsible for being the primary data sources for the backend APIs.  The aim will be to use Lambda on a cron to fetch data periodically from these external services and save the response in an S3 bucket, to limit any tight coupling / dependencies on these external services directly and improve site performance by keeping as much of the active site traffic within AWS as possible.  

#### Meetup.com
[Meetup.com](https://www.meetup.com/) is a site that allows users to create meetup groups and share information about events that group will host, that other users can then travel to and participate in.  Providence Geeks will be focusing on [STEM / STEAM](http://stemtosteam.org/) based meetup groups.

Current Affiliations
- [Kenzan Hack Night](https://www.meetup.com/Kenzan-Providence-Hack-Nights/)
- [ProvJS](https://www.meetup.com/Prov-JS/)

#### Wordpress (Headless CMS)
[Wordpress](https://wordpress.com/) is a popular website building site that is great for blogging and personal sites of all kinds.  In particular, Wordpress supports a [REST API](https://developer.wordpress.org/rest-api/) that allows developers to consume content managed by a Wordpress site directly, all while still providing the ability to use the UI to input that data.  

For the case of Providence Geeks, the intent will be to allow the owners of Providence Geeks to use Wordpress to publish blog posts, and for the backend to interface with that API to provide data back to clients to display as needed for their particular needs.