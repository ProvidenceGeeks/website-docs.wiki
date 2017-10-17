# Overview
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
* Description: The home page will present the user with a series of latest blog posts as well as the events calendar.
* Backend Service Dependencies: None
* Capabilities
    * Show the [Header](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#header)
    * Show the [Footer](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#footer)
    * Show [Hero Banner](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#hero-banner)
    * Show [Navigation(https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#navigation)
    * Show [Blog Posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-posts)
    * Show the [Events Calendar](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events-calendar)

**TODO**
1. **Image**

## Components
These are the various component level, feature specific "building blocks" used throughout the application and referenced in the above Pages section of the Application Design.

### Blog Posts
* Description: The blog posts component will show the latest posts returned from the backend Blog API.
* Backend Service Dependencies: [Blog](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog)
* Capabilities:
    1. Should show the last two blog posts w/title, image, description, post excerpt, and a "show more" link
    1. Show more link should expand to reveal the rest of the blog post's content
    1. A link should sit below the bottom most post to reveal more posts (by 3 count) and continue to appear and reveal until all posts are visible

**TODO**
1. **Image**

### Events Calendar
* Description: The events calendar will show the current month and any events occurring on those days.  It should allow the user to navigate forwards and backwards one month at a time.
* Backend Service Dependencies: [Events](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events)
* Capabilities:
    1. Display the current month days x weeks
    1. Have left / right arrow navigation to load previous and next month, respectively
    1. If there is an event, a badge counter should show on that particular day's tile
    1. Hovering over the counter should reveal a list to the right with the events available on that day
    1. Hovering over the list of events should reveal a balloon with basic metadata about the event like title, group, start time, and link to the page on the external site (e.g. Meetup.com)

**TODO**
1. **Image**

### Footer
* Description: The footer will contain copyright and contact information
* Backend Service Dependencies: None
* Capabilities:
    1. Show a copyright `copyright Providence Geeks 2017`
    2. Providence Geeks Logo is placed at the left-hand side of the footer
    3. Show three Social Networking Services' icons in the footer component:
          * Show Facebook logo icon with link to Facebook page
          * Show Twitter logo icon with link to Twitter profile 
          * Show Slack log icon with links to ProvidenceGeeks/slack sign-in page // Clarify and discuss 10/13
    4. Orientation of the SNS logos/texts:
          * Facebook logo/texts on the left, Twitter in the middle, and Slack placed on the right
 

**TODO**
1. **Image**
2. **Contact Info**

### Header
* Description: The header will contain any prominent logo and branding, as well as any needed site navigation
* Backend Service Dependencies: None
* Capabilities:
    1. Providence Geeks Logo is placed at the left side of the header.
    2. Navigation: Show three Social Networking Services' icons on the top right of the header component:
          a. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
          b. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
          c. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
    2. Hover over each SNS icons displays a pop-up:
          * "Like Us" for Facebook icon
          * "follow Us" for twitter icon
          * "Join Us" for Slack




Hover over each SNS icons displays a pop-up dialogue:
"Like Us" on Facebook icon
"Follow Us" on twitter icon
"Join Us" on Slack
There will be no visual changes to the SNS logos when each asset is hovered over.
The header design comply with the Styleguide (url) standards.
Orientation of the SNS logos:
From left to right, Facebook, Twitter, and Slack.
Collectively right-aligned
Margins: //TODO: Need clarification

### Hero Banner
* Description: The hero banner will contain the homepage title, sub-title //TODO

## Services
Backend services will be available to the application to consume from and to display data on the page.  Technical implementation details can be found [here](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification).

### Blog
At present, will return blog posts made for the website at the endpoint` GET _/api/blog/_` .

### Events
At present, will return a curated list of Meetup.com events at the endpoint `GET _/api/events/_`.

