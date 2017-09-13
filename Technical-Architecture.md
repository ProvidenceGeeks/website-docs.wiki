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
TODO document architecture

## Frontend Webapp
The frontend webapp will be a simple static site intended to interact with backend APIs to get data to populate components with data for things like events and blog posts.  For more information of the actual features of the frontend webapp, please see the [Application Design](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design)

* Library / Framework: [React](https://facebook.github.io/react/)
* Build Tool: [webpack](webpack.js.org)

## Backend API(s)
The backend API(s) will be responsible for managing access to data needed for client browsers and devices, using a RESTful URL design.  The intent is for clients to interact with these APIs only, instead of having to access external APIs directly, which can be practical from a data aggregation concern, as the backend can manage pulling in data from multiple Meetup groups and return a single, normalized response for clients to consumer.  For more information on the APIs available, please see the [API Specification](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification) docs.

* Library / Framework: TBD
* Build Tool: TBD

### External Services
External services will be responsible for being the primary data sources for the backend APIs.  The intent is to try and support the goal of curating multiple users or groups from an external service, and return an aggregated source of truth already processed and made for consumption from client browsers and devices.

#### Meetup.com
[Meetup.com](https://www.meetup.com/) is a site that allows users to create meetup groups and share information about events that group will host, that other users can then travel to and participate in.  Providence Geeks will be focusing on [STEM / STEAM](http://stemtosteam.org/) based meetup groups.

Current Affiliations
- [Kenzan Hack Night](https://www.meetup.com/Kenzan-Providence-Hack-Nights/)
- [ProvJS](https://www.meetup.com/Prov-JS/)

#### Wordpress (Headless CMS)
[Wordpress](https://wordpress.com/) is a popular website building site that is great for blogging and personal sites of all kinds.  In particular, Wordpress supports a [REST API](https://developer.wordpress.org/rest-api/) that allows developers to consume content managed by a Wordpress site directly, all while still providing the ability to use the UI to input that data.  

For the case of Providence Geeks, the intent will be to allow the owners of Providence Geeks to use Wordpress to publish blog posts, and for the backend to interface with that API to provide data back to clients to display as needed for their particular needs.