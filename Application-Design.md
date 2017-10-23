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
    * Show [Navigation](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#navigation)
    * Show [Blog Posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-posts)
    * Show the [Events Calendar](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events-calendar)
* *Image* //TODO
#### Navigation
* Description: Navigation bar will contain events and blog assets which the users can toggle between.
* Backend Service Dependencies: None
* Capabilities:
1. Navigation bar is featured directly under the Hero Banner component.
1. The component is responsive to the browser window and there will be no whitespace when user resize the browser window.
1. Navigation assets:
    1. Assets are collectively left-aligned.
    1. Events: navigates to selected event’s external page on click.
    1. Blog: navigates to blog details page for the selected blog details page on click.
    1. Selected asset will be:
        1. In Bold Texts
        1. Underlined with a bar
        1. Hover over behavior is not active on Navigation Bar assets. 
1. The Navigation bar design complies with the Styleguide (url) standards.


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
* Description: The footer will contain the Providence Geeks logo/branding, copyright, and contact information
* Backend Service Dependencies: None
* Capabilities:
  1. Show a copyright:
     1. `copyright 2017 Providence Geeks`
     1. Placed at the bottom of the footer, left-aligned.
  1. Providence Geeks Logo is placed at the left side of the footer.
  1. Show three Social Networking Services' icons in the footer component:
     1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
     1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
     1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
     1. Link will open in a new tab
  1. Contact Info:
     1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
     1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
     1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
     1. Link will open in a new tab
  1. SNS logos/text orientation:
     1. From left to right, Facebook, Twitter, and Slack.
     1. Collectively center-aligned
  1. Hover over each SNS icons displays a pop-up dialogue:
      1. "Like Us" for Facebook icon
      1. "Follow Us" for twitter icon
      1. "Join Us" for Slack
      1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
  1. There will be no visual changes to the SNS logos when each asset is hovered over.
  1. The footer design comply with the Styleguide (url) standards.
* *Image* //TODO


### Header
* Description: The header will contain the Providence Geeks logo/branding and navigations to three Providence Geeks Social Network pages.
* Backend Service Dependencies: None
* Capabilities/Acceptance Criteria:
1. Providence Geeks Logo is placed at the left side of the header.
1. Navigation: Show three Social Networking Services' icons on the top right of the header component:
    1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
    1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
    1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
    1. Link will open in a new tab
1. Hover over each SNS icons displays a pop-up dialogue:
    1. "Like Us" for Facebook icon
    1. "Follow Us" for twitter icon
    1. "Join Us" for Slack
    1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
1. There will be no visual changes to the SNS logos when each asset is hovered over.
1. The header design comply with the Styleguide (url) standards.
1. Orientation of the SNS logos:
    1. From left to right, Facebook, Twitter, and Slack.
    1. Collectively right-aligned
* *Image* //TODO

### Hero Banner
* Description: The Hero banner includes gallery image, logo type, logo element, and description 
* Backend Service Dependencies: None
* Capabilities:
1. Banner contains Logo type: “Providence Geeks - Connecting Digital Innovators -”
    1 .Logo element (the anchor) is placed below the logo type
    1. Brief description follows the logo element 
    1. For now, the description will be the “Mission” content from facebook.com/providencegeeks/

`“The goal of Providence Geeks is to help Rhode Island’s digital innovators connect, collaborate, and ultimately make the City-State and its geeks info-technology leaders.”`

1. All assets are horizontally and vertically aligned within the component. 
1. Static inner-banner element has 68% opacity 
1. The background image is implemented as a gallery where image changes (rotates) when:
    1. User navigate to another page and return to original page
    1. User closes the tab/window of the browser and revisit the page 
    1. User refreshes the browser page
    1. User navigates from the main page to blog details page, then goes back to the original page via:
         1. deeplinked url
         1. browser’s back button 
1. Toggle between navigation assets (Events and Blog) doesn’t trigger the background image to rotate.
1. The banner design complies with the Styleguide (url) standards.
1. The image should be responsive to the height/width of the browser window.
1. There will be no white space in the component when browser window is resized.


## Services
Backend services will be available to the application to consume from and to display data on the page.  Technical implementation details can be found [here](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification).

### Blog
At present, will return blog posts made for the website at the endpoint` GET _/api/blog/_` .

### Events
At present, will return a curated list of Meetup.com events at the endpoint `GET _/api/events/_`.

