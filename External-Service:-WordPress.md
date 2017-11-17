## WordPress

### Overview
The WordPress API is a feature plugin that is intended to be included in the WordPress core. It provides a RESTful API for interacting with the site remotely and retrieving, adding or inserting content. REST API allows other apps and platforms to interact with WordPress. Since it provides the capability to add and retrieve content from any other client or site, without the need of having WordPress installed on that site, it allows WordPress to be used with any programming language or platform.

The list of all the resources currently supported by the WP REST API is as below:
* Posts
* Pages
* Media
* Custom Post Types
* Post Meta
* Revisions
* Comments
* Terms
* Users

### Getting Started
https://code.tutsplus.com/tutorials/introducing-the-wp-rest-api--cms-24533

### Basic API Usage
We can perform different actions on these resources using HTTP verbs.

#### To get all the posts using the WP REST API, we use the following endpoint:

`GET http://<your-wordpress-domain>/wp/v2/posts`

The above endpoint will return a collection of all the post entities.

#### When the following endpoint is triggered, it returns a particular entity i.e. a post having an id of 100:
   
`GET http://<your-wordpress-domain>/wp/v2/posts/100`

#### Similarly, A POST request creates a new entity and a PUT request replaces that entity with a new version.

`POST http://<your-wordpress-domain>/wp/v2/posts`
`PUT http://<your-wordpress-domain>/wp/v2/posts/100`

### Authentication
TODO

### Integration with PVD Geeks
For integration with Providence Geeks, an instance hosted on [Lightsail](https://amazonlightsail.com/) WordPress site will be stood up and so for for the sake of our architecture, we are treating it as an external service.

#### Environment Info 
- WordPress Instance: http://52.1.40.238/
- WordPress DNS: http://blog.pvdgeeks.org/
- Wordpress Admin: http://blog.pvdgeeks.org/wp-admin/ (reach out for credentials)
- WordPress API: http://blog.pvdgeeks.org/wp-json/