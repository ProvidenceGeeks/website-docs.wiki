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
- Endpoint: [`/api/posts`](https://www.pvdgeeks.org/api/posts)
- Authentication: None
- Request
```
curl http://<domain>/api/posts
```
- Response: An array of "blog post" objects, ordered by the latest first, and oldest last
```javascript
[{
  "id":"1",
  "date":"2017-08-04T12:08:30",
  "date_gmt":"2017-08-04T12:08:30",
  "guid":{
    "rendered":"http:/?p=1"
  },
  "modified":"2017-08-04T12:08:30",
  "modified_gmt":"2017-08-04T12:08:30",
  "slug":"hello-world",
  "status":"publish",
  "type":"post",
  "link":"http://blog.pvdgeeks.org/2017/08/04/hello-world/",
  "title":{
    "rendered":"Hello world!"
  },
  "content":{
    "rendered":"<p>Welcome to WordPress. This is your first post. Edit or delete it, then start writing!</p>\n",
    "protected":false
  },
  "excerpt":{
    "rendered":"<p>Welcome to WordPress. This is your first post. Edit or delete it, then start writing!</p>\n",
    "protected":false
  },
  "author":1,
  "featured_media":0,
  "comment_status": "open",
  "ping_status": "open",
  "sticky":false,
  "template":"",
  "format":"standard",
  "author_name":
  "user",
  "media_details":{
    "thumbnail":null,
    "medium":null,
    "medium_large":null,
    "large":null,
    "full":null
  }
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
- Endpoint: [`/api/events`](https://www.pvdgeeks.org/api/events)
- Authentication: None
- Request:
```
curl http://<domain>/api/events
```
- Response: An array of "event" objects, ordered in chronological order based on event date / time
```javascript
[{
  "id": "dpvcnkyxcbhb",
  "created": 1409946411000,
  "name": "Talk, Share, Learn",
  "status": "upcoming",
  "time": 1515196800000,
  "updated": 1409946565000,
  "utc_offset": -18000000,
  "waitlist_count": 0,
  "yes_rsvp_count": 1,
  "link": "https://www.meetup.com/Rhode-Island-Makers-Microcontrollers-Robotics-Meetup/events/dpvcnkyxcbhb/",
  "description": "<p>We have been working on some awesome quad copter and robotic platforms. Come check it out. Also share anything about electronics/robotics/arduino/projects.</p> ",
  "visibility": "public",
  "group": {
    "created": 1372017060000,
    "name": "Rhode Island Makers, Microcontrollers & Robotics  Meetup",
    "id": 9054732,
    "join_mode": "open",
    "lat": 41,
    "lon": -71,
    "urlname": "Rhode-Island-Makers-Microcontrollers-Robotics-Meetup",
    "who": "Hackers",
    "localized_location": "Warwick, RI",
    "region": "en_US",
    "group_photo": "https://secure.meetupstatic.com/photos/event/6/4/0/c/600_414085612.jpeg"
  },
  "venue": {
    "id": "4406582",
    "name": "Panera Bread",
    "lat": 41,
    "lon": -71,
    "repinned": "false",
    "address_1": "1000 Bald Hill Rd",
    "city": "Warwick",
    "country": "us",
    "localized_country_name": "USA",
    "zip": "02886",
    "state": "RI"
  }
}, {

  //...

}]
```