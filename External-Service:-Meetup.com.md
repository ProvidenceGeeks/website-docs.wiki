## Meetup.com

### Overview
Meetup is an online social networking website/ mobile app which aims at facilitating group meeting in various localities around the world. Meetup serves a platform for people with same interests to find and join the groups, participate in many events, create their own events  and extend their community.

### Getting Started
Links: https://www.meetup.com/meetup_api/

### Basic API Usage
The Meetup API provides simple RESTful services which allow developers to use the topics, groups and events hosted and created on Meetup in their own applications.

~ Basic example how to use the API

Mettup API uses a set of core methods and a common request format. These are combined to form a URL that returns the requested information. Unless otherwise specified, response payloads are returned in JSON format.

The Meetup API supports the Cross-Origin Resource Sharing (CORS) specification which allows browser clients hosted on a domain other than api.meetup.com to communicate directly with the API.
		
~ Example below shows an API call that lists Meetup groups near a specified location.

Code:
https://api.meetup.com1/find/groups2?zip=11211&radius=1&category=253&order=members4

Explanation:

1. api.meetup.com -- the API host for REST API
2. /find/groups -- the method you're calling, represented as a path
3. args -- zip, radius, & category limit the results by geography and area of interest
4. order -- how to order the results, in this case by # of members. To reverse the sorting order, you include the parameter "desc=desc" or "desc=true".

Authentication:
Most Meetup API endpoints require member authentication for context. There are different authentication methods suggested for different kinds of applications.
For detail information about authentication, visit https://www.meetup.com/meetup_api/auth/

### Integration with PVD Geeks
Example: 

#Getting a list of meetups for Kenzan's Providence Hack Night.

~ Below is the cURL request:
$ curl -X GET \https://api.meetup.com/Kenzan-Providence-Hack-Nights/events

~ Below is the response:

[{"created":1505223691000,"id":"243301110","name":"Getting Started With Serverless Architecture (FaaS)","status":"upcoming","time":1509055200000,"updated":1505223691000,"utc_offset":-14400000,"waitlist_count":0,"yes_rsvp_count":13,"venue":{"id":24107943,"name":"Kenzan -  Hope Artiste Village, #701","lat":41.863304138183594,"lon":-71.3995590209961,"repinned":false,"address_1":"999 Main St.","city":"Pawtucket","country":"us","localized_country_name":"USA","zip":"","state":"RI"},"group":{"created":1419357775000,"name":"Kenzan Providence Hack Nights","id":18270544,"join_mode":"open","lat":41.869998931884766,"lon":-71.38999938964844,"urlname":"Kenzan-Providence-Hack-Nights","who":"Hackers","localized_location":"Pawtucket, RI","region":"en_US"},"link":"https://www.meetup.com/Kenzan-Providence-Hack-Nights/events/243301110/","description":"<p>In this meetup we'll learn about what a serverless architecture is and why they are growing in popularity. </p> <p>We will discuss the key players in a serverless API build on the AWS platform, then build our own API from scratch using AWS API Gateway and Lambda functions.</p> <p>//  \u2014\u2014\u2014\u2014 Schedule \u2014\u2014\u2014\u2014 </p> <p>6:00pm - Doors open for everyone; snacks and beverages available.</p> <p>6:30pm - Presentation by Marie Schmidt</p> <p>7:00pm - Networking Break</p> <p>7:15 pm - AWS API Gateway demo/lab</p> <p>// \u2014\u2014\u2014\u2014                 \u2014\u2014\u2014\u2014\u2014</p> ","visibility":"public"}]Kenzan’s-MacBook-Pro:~
