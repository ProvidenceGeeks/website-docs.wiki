# Overview (WORK IN PROGRESS!!!)
The goal of Providence Geeks website is ultimately to help bring the Rhode Island tech community together, but providing a central place to find information related to meetup dates, current events, media and content, and anything else that best suits the needs of the community!

**Note:** As this space is intended more to document the actual capabilities and features of the website for users, information specific to the technologies of this project can be found in the [Technical Architecture](https://github.com/ProvidenceGeeks/website-docs/wiki/Technical-Architecture) wiki.

## Features and Capabilities
Continuing in the spirit laid out above, the current development plan for the MVP is to support some basic features for users:
1. Provide contact information about Providence Geeks (e.g. an about / contact section)
1. Communicate branding and marketing efforts
1. Provide [blog posts]() from the founders to discuss events, plans, etc
1. Provide an [events calendar](), sourced from a curated list of Meetup.com groups

## Styleguide
TODO / TBD

## Pages
As of now, a single page, "Home", will be available to present the above features and capabilities outlined above

### Home Page
* Description: The home page will present the user with a series of latest blog posts as well as the events calendar
* Backend Service Dependencies: None
* Capabilities
    * Show a [Header](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#header)
    * Show a [Footer](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#footer)
    * Show [Blog Posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-posts)
    * Show an [Events Calendar](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events-calendar)

## Components
The various component level, feature specific "building blocks" used throughout the application

### Blog Posts
* Description: The blog will contain any prominent logo and branding, as well as any site navigation
* Backend Service Dependencies: [Blog](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog)
* Capabilities:
    * xyz
    * abc 

### Events Calendar
* Description: The events calendar will contain any prominent logo and branding, as well as any site navigation
* Backend Service Dependencies: [Events](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events)
* Capabilities:
    * xyz
    * abc 

### Footer
* Description: The footer will contain copyright and contact information\
* Backend Service Dependencies: None
* Capabilities:
    * xyz
    * abc

### Header
* Description: The header will contain any prominent logo and branding, as well as any needed site navigation
* Backend Service Dependencies: None
* Capabilities:
    * xyz
    * abc 

## Services
Backend services will be available to the application to consume from and to display data on the page.  Technical implementation details can be found [here](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification).

### Blog
At present, will return blog posts made for the website at the endpoint _/api/blog/_.

### Events
At present, will return a curated list of Meetup.com events at the endpoint _/api/events/_

