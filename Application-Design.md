# Overview
The goal of Providence Geeks website is ultimately to help bring the Rhode Island tech community together, but providing a central place to find information related to meetup dates, current events, media and content, and anything else that best suits the needs of the community!

**Note:** As this space is intended more to document the actual capabilities and features of the website for users, information specific to the technologies of this project can be found in the [Technical Architecture](https://github.com/ProvidenceGeeks/website-docs/wiki/Technical-Architecture) wiki.

## Features and Capabilities
Continuing in the spirit laid out above, the current development plan for the MVP is to support some basic features for users:
1. Provide contact information about Providence Geeks (e.g. an about / contact section)
1. Communicate branding and marketing efforts
1. Provide [blog posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-posts) from the founders to discuss events, plans, etc.
1. Provide a [blog details](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-details) page to display full blog content
1. Provide an [events list](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events-list), sourced from a curated list of Meetup.com groups

## Design types
1. [Desktop](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#desktop-application-design)
1. [Mobile](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-application-design)

## Styleguide
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/pvd-geeks-styleguide-2017.png" width="50%" height="50%">

# Desktop Application Design

### Common Features
Currently, Favicon is the only common feature to be listed.
#### Favicon
* **Description:** Favicon will be displayed throughout the Providence Geeks website.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1.  Shows the Providence Geeks logo in the browser's tab in both pinned and unpinned modes.
    1.  Shows the Providence Geeks logo in the when the site is bookmarked.
    1.  Providence Geeks anchor logo element in Denim theme is used as the favicon.

## Pages
"Home" and "Blog Details" pages will be available to present features and capabilities outlined [above](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#features-and-capabilities). 

### Home Page
* **Description:** The home page will present the user with a series of latest blog posts as well as the events list.
* **Backend Service Dependencies:** None
* **Capabilities:**
    * Show the [Header](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#header)
    * Show the [Footer](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#footer)
    * Show [Hero Banner](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#hero-banner)
    * Show [Navigation](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#navigation)
    * Show [Blog Posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-posts)
    * Show the [Events List](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events-list)
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/homepage-events-list.jpg" width="25%" height="25%">

### Blog Details Page
* **Description:** Blog details page will contain a Hero-banner, Blog contents, Social icons and other sharing methods.
* **Backend Service Dependencies:** Posts API
* **Capabilities:**
    1. Hero banner: featured image on the Blog Posts becomes the hero banner image.
        1. Includes Blog title, author, and date.
        1. Date format: MM/DD/YY 
    1. Blog contents are featured below the banner.
        1. Image - fed via Posts API; location is determined by Content Manager.
        1. Caption fed via Posts API.
        1. Sub-Headline is fed via Posts API.
    1. Share/Social Icons:
        1. Icons are located at the left-top by the blog content, vertically oriented.
        1. Facebook, Twitter, and LinkedIn icons
            1. User clicks on the Facebook, Twitter, and LinkedIn icon in order to share the blog link.
            1. Clicking on either icons will open a new window.
            1. Navigates to a user’s Facebook or Twitter accounts; or
            1. Login page if not logged in.
        1. Clicking on the mail icon will open a new window to open user’s email.
        1. Clicking on Print will open the Printing console to print the blog in PDF format.
        1. Icon sizes are responsive to the length  of the content.
    1. Leave a comment
        1. Leave comment directly on the details page:
        1. Leave comment form is located under the Blog, followed by “Post” button.
            1. "Post" button is vertically left-aligned within the field.
        1. comments will be displayed under the Blog contents.
    1. There will be no hover-over function on the blog details page.
    1. Blog details page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the height/width of the browser window.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/blog-details.jpg" width="25%" height="25%">

## Components
These are the various component level, feature specific "building blocks" used throughout the application and referenced in the above Pages section of the Application Design.

### Blog Posts
* **Description:** Blog list will be displayed when user select the “Blog” on the Navigation Bar. It is located under the Navigation bar and above Footer.
* **Backend Service Dependencies:** Posts API
* **Capabilities:**
    1. There is no header for Blog Posts component.
    1. Two rows and three columns of blog posts until reaching “Load More” button.
       1. Column will remain three rows.
    1. Blog images are static, fed via Posts API.
    1. Each blog field contains an image, title, author, and date.
       1. Date format: MM/DD/YY
    1. Blog title is featured directly on the image, horizontally-bottom and vertically center-aligned.
    1. Social icons (Facebook/Twitter) displayed on the top-right of each blog image.
        1. User clicks on the Facebook or Twitter icons in order to share blog link.
        1. Clicking on either icons will open a new pop up window.
        1. Navigates to a user’s Facebook or Twitter accounts; or
        1. Login page if not logged in.
    1. Blog summary is located below each blog image.
        1. word limit: 160 characters.
        1. Blog summaries are fed via Posts API
    1. “Read More” and an arrow:
         1. Located at the left-bottom of each blog field.
         1. Clicking on either assets will take to the blog details page.
         1. It will navigate on the same browser page.
    1. Images are center aligned within each blog field.
    1. Description texts are left-aligned within each blog field.
    1. Two rows and three columns of events until reaching “Load More” button.
        1. Column will remain three rows.
    1. Load More button
        1. Is center-aligned within the component.
        1. On click, two more rows of blogs will load.
        1. If there are three or less blogs left to load, only one more row will be loaded.
    1. Hover-over function is not active on any of the assets on the blog page.
    1. Blogs are listed and ordered chronologically
        1 . The most recent post at the top, oldest at the bottom.
    1. Blog page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the height/width of the browser window.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/blog-posts.jpg" width="25%" height="25%">

### Events List
* **Description:** Events will be displayed when user navigates to the Homepage; or when user toggle the Blog List to Events List by selecting “Events” on Navigation Bar. It is located under the
Navigation bar and above Footer.
* **Backend Service Dependencies:** Events API
* **Capabilities:**
    1. Sub-header:
        1. Is named “Upcoming Events”
        1. Is left-aligned
    1. Two rows and three columns of events until reaching “Load More” button.
        1. Column will remain three rows.
    1. Event images are static fed via events API.
    1. Event name is featured at the bottom of the event image; vertically center-aligned.
    1. Clicking on Event Name navigates user to the corresponding event's page in meetup.com.
    1. Event Description
        1. Featured below the Event image
        1. Word Limit: 160 characters.
        1. Fits to the image width.
        1. Text contents are left-aligned within the field.
        1. The contents are fed via events API.
    1. Date/Time is also fed via Events API.
        1. Featured at the bottom-left of each event.
        1. Date format: MM/DD/YY
        1. Time format: HH:mm AM/PM
    1. Share Call-to-Action Social icons:
        1. Featured at the bottom-right of each event.
        1. User clicks on the Facebook or Twitter icons in order to share.
        1. Clicking on either icons will open a new pop up window.
        1. Navigates to a user’s Facebook or Twitter accounts to share the event's link; or
        1. Login page if not logged in.
    1. Load More button:
        1. On click, two more rows of events will load.
        1. If there are Three or less events left to load, only one more row will be loaded.
    1. Events are ordered chronologically (determined by Date/Time).
    1. Hover over function is not active on Events List page.
    1. Upcoming events with closer dates (to the current date) will be on the top.
    1. Events page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the height/width of the browser window.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/events-list.jpg" width="25%" height="25%">

### Footer
* **Description:** The footer will contain the Providence Geeks logo/branding, copyright, and contact information
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Show a copyright:
        1. `copyright 2017 Providence Geeks`
        1. Placed at the bottom of the footer, left-aligned.
    1. Providence Geeks Logo is placed at the left side of the footer.
    1. Show three Social Networking Services' icons in the footer component:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
    1. Contact Info:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
    1. SNS logos/text orientation:
        1. From left to right, Facebook, Slack, and Twitter.
        1. Collectively center-aligned
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. The footer design comply with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the height/width of the browser window.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/footer.jpg" width="50%" height="50%">

### Header
* **Description:** The header will contain the Providence Geeks logo/branding and navigations to three Providence Geeks Social Network pages.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Providence Geeks Logo is placed at the left side of the header.
    1. Navigation: Show three Social Networking Services' icons on the top right of the header component:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. The header design comply with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Orientation of the SNS logos:
        1. From left to right, Facebook, Slack, and Twitter.
        1. Collectively right-aligned
        1. Component and all assets should be responsive to the height/width of the browser window.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/header.jpg" width="50%" height="50%">

### Hero Banner
* **Description:** The Hero banner includes gallery image, logo type, logo element, and description
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Banner contains Logo type: “Providence Geeks - Connecting Digital Innovators -”
        1. Logo element (the anchor) is placed below the logo type
        1. Brief description follows the logo element
        1. For now, the description will be the “Mission” content from http://facebook.com/providencegeeks/
        > “The goal of Providence Geeks is to help Rhode Island’s digital innovators connect, collaborate, and ultimately make the City-State and its geeks info-technology leaders.”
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
    1. The banner design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the height/width of the browser window.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/hero-banner.jpg" width="50%" height="50%">

### Navigation-bar
* **Description:** Navigation bar will contain events and blog assets which the users can toggle between.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Navigation bar is featured directly under the Hero Banner component.
    1. The component is responsive to the browser window and there will be no whitespace when user resizes the browser window.
    1. Navigation assets:
        1. Assets are collectively left-aligned.
        1. Events: main component will display list of upcoming events via Events API.
        1. Blog: main component will display list of blog posts via Posts API.
        1. Selected asset will be:
            1. In Bold Texts.
            1. Underlined with a bar.
            1. Hover over behavior is not active on Navigation Bar assets.
    1. Component and all assets should be responsive to the height/width of the browser window.
    1. The Navigation bar design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/navigation-bar.jpg" width="50%" height="50%">

# Mobile Application Design 
## Pages
"Home" and "Blog Details" pages will be available to present features and capabilities outlined [above](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#features-and-capabilities). 

### Common Features
Currently, Favicon is the only common feature to be listed.
#### Favicon
* **Description:** Favicon will be displayed throughout the Providence Geeks website.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1.  Shows the Providence Geeks logo in the browser's tab in both pinned and unpinned modes.
    1.  Shows the Providence Geeks logo in the when the site is bookmarked.
    1.  Providence Geeks anchor logo element in Denim theme is used as the favicon.

### Home Page
* **Description:** The home page will present the user with a series of latest blog posts as well as the events list.
* **Backend Service Dependencies:** None
* **Capabilities:**
    * Show the [Header](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-header)
    * Show the [Footer](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-footer)
    * Show [Hero Banner](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-hero-banner)
    * Show [Navigation](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-navigation)
    * Show [Blog Posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-blog-posts)
    * Show the [Events List](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#mobile-events-list)
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-homepage-events-list.jpg" width="25%" height="25%">

### Mobile Blog Details Page
* **Description:** Blog details page will contain a Hero-banner, Blog contents, Social icons and other sharing methods.
* **Backend Service Dependencies:** Posts API
* **Capabilities:**
    1. Hero banner: featured image on the Blog Posts will be the hero banner image.
   	1. Includes Blog post title; author and date featured under the title.
              1. Date format: MM/DD/YY
        1. Center-aligned
    1. Share/Social Icons:
        1. Icons are featured directly under the Hero-Banner.
        1. Icons are horizontally oriented.
        1. They are vertically left-aligned within the field.
        1. Icons order: Facebook, Twitter, LinkedIn, Email from left to right.
        1. Facebook, Twitter, and LinkedIn icons:
            1. User clicks on the Facebook, Twitter, and LinkedIn icon in order to share the blog link.
            1. Clicking on either icons will open  user’s mobile app to share the blog link; or otherwise,
            1. Navigates to a user’s Facebook, Twitter, or LinkedIn accounts to share the blog link on new browser window: 
            1. Login page if no app is available on the device.
        1. Clicking on the mail icon will open a new window to open user’s email.
        1. Icon sizes are responsive to the length  of the content.
    1. Blog contents are featured below the Social icons:
        1. Content is displayed in one column.
        1. Image(s) and caption(s) is center-aligned within the field.
        1. Image - fed via Posts API; location is determined by Content Manager.
        1. Caption fed via Posts API.
        1. Sub-Headline is fed via Posts API.
    1. Leave a comment
        1. Leave comment directly on the details page.
        1. Leave comment form is located under the blog contents after the horizontal line, followed by “Post” button.
        1. “Leave a comment” is initially displayed in the comment box.
        1. 500 characters for a comment.
        1. "Post" button is left-aligned within the component.
        1. comments will be displayed under the Blog contents.
    1. Infinite Scrolling (mobile exclusive feature):
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content 
    1. There will be no hover-over function on the blog details page.
    1. Blog details page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are responsive to the screen size.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-blog-details.jpg" width="25%" height="25%">

## Components
These are the various component level, feature specific "building blocks" used throughout the application and referenced in the above Pages section of the Mobile Application Design.

### Mobile Blog Posts
* **Description:** Blog list will be displayed when user select the “Blog” on the Navigation Bar. It is located under the Navigation bar and above Footer.
* **Backend Service Dependencies:** Posts API
* **Capabilities:**
One column, three rows of blog posts are displayed initially.
      1. Column will remain as 1 row.
      1. Blog images are static, fed via Posts API.
      1. Each blog field contains an image, title, author, and date.
             1. Date format: MM/DD/YY
      1. Blog title is featured below the image, vertically left-aligned.
      1. Author and date are displayed below and vertically aligned to the title.
      1. Social icons (Facebook/Twitter) displayed on the top-right of each blog image.
        1. User clicks on the Facebook or Twitter icons in order to share blog link.
        1. Clicking on either icons will open a new pop up window.
        1. Navigates to a user’s Facebook or Twitter accounts; or
        1. Login page if not logged in.
    1. Blog summary is located below each blog image.
        1. Summary contents are left-aligned within the field.
        1. word limit: 160 characters.
        1. Blog summaries are fed via Posts API.
    1. Images are center aligned within each blog field.
         1. Clicking on either assets will take to the blog details page.
         1. It will navigate on the same browser page.
    1. Hover-over function is not active on any of the assets on the blog page.
    1. Blogs are listed and ordered chronologically
        1 . The most recent post at the top, oldest at the bottom.
    1. Infinite Scrolling (mobile exclusive feature):
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content 
    1. Blog Posts design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are all responsive to screen size.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-blog-posts.jpg" width="25%" height="25%">

### Mobile Events List
* **Description:** Events will be displayed when user navigates to the Homepage; or when user toggle the Blog List to Events List by selecting “Events” on Navigation Bar. It is located under the
Navigation bar and above Footer.
* **Backend Service Dependencies:** Events API
* **Capabilities:**
    1. Header:
        1. Is named “Upcoming Events”
        1. Is left-aligned
    1. Three rows, two columns of events will be listed initially
        1. Column will remain two rows.
    1. Event images are static fed via events API. 
    1. Event name is featured at the bottom of the event image; vertically center-aligned.
    Clicking on Event Name navigates user to the Event website (Meetup.com).
    1. Event Description
        1. Featured below the Event image. 
        1. Word Limit: 160 characters.
        1. Fits to the image width.
        1. Left-aligned within the field.
        1. The contents are fed through events API.
    1. Date/Time is also fed via events API. 
        1. Featured at the bottom-left of each event.
        1. Date format: MM/DD/YY
        1. Time format: HH:mm AM/PM
    1. Share Call-to-Action Social icons
        1. Featured at the bottom-right of each event.
        1. Clicking on either icons will open  user’s mobile app to share the event link; or otherwise,
        1. Navigates to a user’s Facebook, Twitter, or LinkedIn accounts to share the event link on new browser window: 
        1. Login page if no app is available on the device.
    1. Events are ordered chronologically (determined by Date/Time).
    1. Infinite Scrolling (mobile exclusive feature):
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content 
    1. Upcoming events with closer dates (to the current date) will be displayed on top.
    1. Events List design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are all responsive to screen size.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-events-list.jpg" width="25%" height="25%">

### Mobile Footer
* **Description:** The footer will contain the Providence Geeks logo/branding, copyright, and contact information
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Show a copyright:
        1. `copyright 2017 Providence Geeks`
        1. Placed at the bottom of the footer, left-aligned.
    1. Providence Geeks Logo is placed at the left side of the footer.
    1. Clicking on the Providence Geeks logo will navigate back to the landing page with Events List displayed.
    1. Show three Social Networking Services' icons in the footer component:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in user's native app; or
           1. will open in a new tab 
    1. Contact Info:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
    1. SNS logos/text orientation:
        1. From left to right, Facebook, Slack, and Twitter.
        1. Collectively center-aligned
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. Footer design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are all responsive to screen size.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-footer.jpg" width="50%" height="50%">

### Mobile Header
* **Description:** The header will contain the Providence Geeks logo/branding and navigations to three Providence Geeks Social Network pages.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Providence Geeks Logo is placed at the left side of the header.
    1. Clicking on the Providence Geeks logo will navigate back to the landing page with Events List displayed.
    1. Navigation: Show three Social Networking Services' icons on the top right of the header component:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. Orientation of the SNS logos:
        1. From left to right, Facebook, Slack, and Twitter.
        1. Collectively right-aligned
    1. Header design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are all responsive to screen size.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-header.jpg" width="50%" height="50%">

### Mobile Hero Banner
* **Description:** The Hero banner includes gallery image, logo type, logo element, and description
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Banner contains Logo type: “Providence Geeks - Connecting Digital Innovators -”
        1. The anchor logo element is placed below the logo type.
        1. Brief description follows the logo element.
        1. For now, the description will be the “Mission” content from http://facebook.com/providencegeeks/: 
        > “The goal of Providence Geeks is to help Rhode Island’s digital innovators connect, collaborate, and ultimately make the City-State and its geeks info-technology leaders.”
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
    1. Hero-banner design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are all responsive to screen size.
    1. There will be no white space in the component when browser window is resized.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-hero-banner.jpg" width="50%" height="50%">

### Mobile Navigation-bar
* **Description:** Navigation bar will contain events and blog assets which the users can toggle between.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Navigation bar is featured directly under the Hero Banner component.
    1. The component is responsive to the browser window and there will be no whitespace when user resizes the browser window.
    1. Navigation assets:
        1. Assets are collectively left-aligned.
        1. Events: main component will display list of upcoming events via Events API.
        1. Blog: main component will display list of blog posts via Posts API.
        1. Selected asset will be:
            1. In Bold Texts.
            1. Underlined with a bar.
            1. Hover over behavior is not active on Navigation Bar assets.
    1. Navigation bar design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and assets are all responsive to screen size.
* **Image:**
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-navigation-bar.jpg" width="50%" height="50%">


## Services
Backend services will be available to the application to consume from and to display data on the page.  Technical implementation details can be found [here](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification).

### Blog
At present, will return blog posts made for the website at the endpoint` GET _/api/blog/_` .

### Events
At present, will return a curated list of Meetup.com events at the endpoint `GET _/api/events/_`.
