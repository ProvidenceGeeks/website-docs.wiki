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

Getting a list of meetups for Kenzan's Providence Hack Night.

~ send search data with GET request
curl --request GET 'http://www.meetup.com/results?search_query=my_keyword'

-> Where my_keyword in our case would be Kenzan’s Providence Hack night