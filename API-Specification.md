## Overview
This will detail the public APIs for the Providence Geeks website and how client can consume them and what to expect from the responses.  

## API Design
Following a micro-service, RESTful API approach and per the [Technical Architecture](https://github.com/ProvidenceGeeks/website-docs/wiki/Technical-Architecture), each resource will have the following in common:
1. Sit behind API Gateway
1. Run on its own dedicated EC2 instance
1. Own all requests to a given endpoint
1. Gets data from a `.json` file, hosted in S3, which is written to by a Lambda service.  This Lambda service would be fetching data from an external service (like Meetup.com)
1. Be written in Java, based on [Spring Boot](https://projects.spring.io/spring-boot/)

## Starting a new API repo
Backend API projects will use Spring Boot.  To spin up a new API project, please follow these steps
1. In order to create a new project, go to [Spring Initializer](http://start.spring.io).  
2. Select a Maven project and enter the **group** (*com.providencegeeks*) and **artifact** (*website-api-xxx*). 
3. Add dependencies
    * Rest Repositories
    * Web
4. A zip file of the project would be downloaded
5. Open it in the root of the repository 
7. Commit the changes (including the provided _.gitignore_, _.mvn/_, _mvnw / mvnw.cmd_)

## Resources
### Posts
#### Overview
The Posts API manages data around the WordPress external service.  WordPress will be used as a GUI by Providence Geeks admins, and that data will be exposed through this API.  

For more information on integration with WordPress please [this doc](https://github.com/ProvidenceGeeks/website-docs/wiki/External-Service:-WordPress).

#### GET
- Endpoint: `/api/posts`
- Authentication: None
- Request
```
curl http://<domain>/api/posts
```
- Response: An array of "blog post" objects, ordered by the latest first, and oldest last
```javascript
[{
  "id": 1,
  "title": "First blog post!"
  "body": "This is where all the content goes!"
  "image": "http://www.path.com/to/an/image"
  "posted": 1506526717
} , {
  "id": 2,
  "title": "Second blog post!"
  "body": "This is where all the content goes!"
  "image": "http://www.path.com/to/an/image"
  "posted": 1603527717
}, {
  //...
}]
```
### Events
#### Overview
The Events API manages data around event related data from external services.  Meetup.com will be used initially as a source of truth, with that data getting pulled in and saved in S3 by a Lambda function and made available to the Events API.  The groups to be queried from Meetup.com and saved will be maintained in a static properties file within the project.

For more information on integration with Meetup.com please [this doc](https://github.com/ProvidenceGeeks/website-docs/wiki/External-Service:-Meetup.com).

Meetup.com Group Affiliations
- [ProvJS](https://www.meetup.com/Prov-JS/)
- [Kenzan Providence Hack Night](https://www.meetup.com/Kenzan-Providence-Hack-Nights/events/243300904/)
- [Girl Develop It Providence](https://www.meetup.com/Girl-Develop-It-Providence/)
- [Tech Collective Meetups](https://www.meetup.com/Tech-Collective-Meetups/)
- [MojoTech Meetups](https://www.meetup.com/MojoTech-Meetups/)
- [Rhode Island Makers, MicroControllers, and Robotics](https://www.meetup.com/Rhode-Island-Makers-Microcontrollers-Robotics-Meetup/)
- [Providence UX Meetup](https://www.meetup.com/ux-meetup/)
- [Intracity Geeks](https://www.meetup.com/IntraCityGeeks/)
- [The Wordpress RI Meetup Group](https://www.meetup.com/WordPressRI/)

#### GET
- Endpoint: `/api/events`
- Authentication: None
- Request:
```
curl http://<domain>/api/events
```
- Response: An array of "event" objects, ordered in chronological order based on event date / time
```javascript
[{
  "id": 1,
  "name": "A cool meetup event"
  "description": "This is where the description goes!"
  "group": "Prov.JS",
  "startTime": 1506526717,
  "endTime": 1506526717,
  "link": "https://www.meetup.com/Prov-JS/events/242770905/"
  "type": "meetup"
} , {
  "id": 2,
  "name": "Our cool tech event"
  "description": "This is where the description goes!"
  "group": "Kenzan Hack Night",
  "startTime": 1606526717,
  "endTime": 1606526717,
  "link": "https://www.meetup.com/Kenzan-Providence-Hack-Nights/events/243300904/"
  "type": "meetup"
}, {
  //...
}]
```