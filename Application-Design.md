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

## Styleguide
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/pvd-geeks-styleguide-2017.png" width="50%" height="50%">

### Breakpoints:
* Tablet / Desktop: > 320px
* Mobile: < = 320px

## Common Features
Currently, Favicon is the only common feature to be listed.
### Favicon
* **Description:** Favicon will be displayed throughout the Providence Geeks website.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1.  Shows the Providence Geeks logo in the browser's tab in both pinned and unpinned modes.
    1.  Shows the Providence Geeks logo in the when the site is bookmarked.
    1.  Providence Geeks anchor logo element in Denim theme is used as favicon.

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

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/homepage-events-list.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-homepage-events-list.jpg" width="10%" height="10%">

### Blog Details Page
* **Description:** Blog details page will contain a Hero-banner, Blog contents, Social icons and other sharing methods.
* **Backend Service Dependencies:** [Posts API](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification#posts)
* **Capabilities:**
    1. Hero banner: featured image on the Blog Posts becomes the hero banner image.
        1. Includes Blog title, author, and date.
        1. Collectively center-aligned.
        1. Title is featured at the top.
        1. Author and Date are featured under the title.
        1. Date format: MM/DD/YY
    1. Blog contents are featured below the banner.
        1. On mobile screens, Social icons are featured under the banner.
        1. Blog content is displayed in a single column.
        1. A user scrolls down to read the full contents of the blog.
    1. Blog image - fed via Posts API; location is determined by Content Manager.
        1. Center-aligned within its field.
        1. Caption is featured under the image.
            1. Center-aligned within its field.
            1. Caption fed via Posts API.
    1. Sub-Headline is fed via Posts API.
    1. Share Social Icons:
        1. Icons are located at the left-top by the blog content, vertically oriented.
        1. On mobile screens, horizontally oriented.
    1. Facebook, Twitter, and LinkedIn icons
        1. User clicks on the Facebook, Twitter, and LinkedIn icon in order to share the blog link.
        1. Clicking on either icons will open a new window.
            1. On a mobile device, it opens the user’s native app if available.
        1. Navigates to a user’s Facebook or Twitter accounts to share the blog link.
    1. Clicking on the mail icon will open a new window to open user’s email.
        1. On a mobile device, it opens a the user's default email in the native app if available.
        1. Clicking on Print will open the Printing console to print the blog in PDF format.
            1. Print icon will not be displayed when accessed by a mobile device.
    1. Leave a comment
        1. A user can comment directly on the blog details page.
        1. “Leave a comment” is initially displayed in the comment box.
        1. limits up to 500 characters per comment.
        1. After a user clicks on the "Post" button, comment will be displayed under the Blog contents.
        1. Leave comment form is located at the end of the Blog, followed by “Post” button.
            1. "Post" button is vertically left-aligned within its field.
            1. Comment form will not be visible until the user reaches to the end of the blog.
    1. There will be no hover-over function on the blog details page.
    1. Blog details page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/blog-details.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-blog-details.jpg" width="10%" height="10%">

## Components
These are the various component level, feature specific "building blocks" used throughout the application and referenced in the above Pages section of the Application Design.

### Blog Posts
* **Description:** Blog list will be displayed when user select the “Blog” on the Navigation Bar. It is located under the Navigation bar and above Footer.
* **Backend Service Dependencies:** [Posts API](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification#posts)
* **Capabilities:**
    1. There is no header for Blog Posts component.
    1. Blog posts are displayed in a format of two-row and three-column until reaching “Load More” button.
        1. Columns will remain in three-column format.
        1. On mobile screen, posts will be displayed in three-row and one-column format.
            1. Column will remain in one-column format.
    1. Blog images are static, fed via Posts API.
    1. Each blog field contains an image, title, author, and date.
        1. Title is featured under the images.
        1. Author and date are featured under the tile.
        1. Collectively center-aligned.
        1. Date format: MM/DD/YY
    1. Social icons (Facebook/Twitter) displayed next to the title, author, and date.
        1. Will be vertically right-aligned.
        1. User clicks on the Facebook or Twitter icons in order to share blog link.
        1. Clicking on either icons will open a new pop up window.
            1. On a mobile device, it opens the user's native app if available.
    1. Navigates to a user’s Facebook or Twitter accounts.
    1. Blog summary is located under each blog image.
        1. word limit: 160 characters.
        1. Left-aligned within its field.
        1. Blog summaries are fed via Posts API.
    1. “Read More” and an arrow:
        1. Located at the left-bottom of each blog field.
        1. Clicking on either assets will take to the blog details page.
        1. It will navigate on the same browser page.
    1. Images are center aligned within each blog field.
        1. Clicking on the image will take to the blog details page.
        1. It navigates on the same browser page.
    1. Two rows and three columns of events until the user scrolls to load more contents.
        1. Column will remain three-column view.
    1. Infinite Scrolling:
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content.
    1. Hover-over function is not active on any of the assets on the blog page.
    1. Blogs are listed and ordered chronologically
         1. The most recent post at the top, oldest at the bottom.
    1. Blog page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/blog-posts.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-blog-posts.jpg" width="10%" height="10%">

### Events List
* **Description:** Events will be displayed when user navigates to the Homepage; or when user toggle the Blog List to Events List by selecting “Events” on Navigation Bar. It is located under the
Navigation bar and above Footer.
* **Backend Service Dependencies:** [Events API](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification#events)
* **Capabilities:**
    1. Sub-header:
        1. Is named “Upcoming Events.
        1. Is vertically left-aligned.
        1. List is displayed in two-row and three-column format until the user scrolls to load more contents.
            1. Column will remain in three-row format.
            1. On mobile screen, the list is displayed in three-row and two-column format.
                1. Colum will remain in two-column format.
                1. "Load More" button will not be displayed on mobile screens.
    1. Event images are static fed via events API.
         1. Vertically center-aligned within its field.
    1. Event name is featured at the bottom of the event image; vertically center-aligned.
    1. Clicking on Event Name navigates user to the corresponding event's page in meetup.com.
    1. Event Description:
         1. Featured below the Event image
         1. Word Limit: 160 characters.
         1. Fits to the image width.
         1. Text contents are left-aligned within the field.
         1. The contents are fed via events API.
    1. Date/Time is also fed via Events API.
         1. Featured at the bottom-left of each event.
         1. Vertically left-aligned within its field.
         1. Date format: MM/DD/YY
         1. Time format: HH:mm AM/PM
    1. Share Call-to-Action Social icons:
        1. Featured next to the Date/Time.
        1. Vertically right-aligned.
        1. User clicks on the Facebook or Twitter icons in order to share.
        1. Clicking on either icons will open a new pop up window.
            1. On a mobile device, it opens the user's native app if available.
        1. Navigates to a user’s Facebook or Twitter accounts to share the event's link.
    1. Events are ordered chronologically (determined by Date/Time).
        1. Upcoming events with closer dates (to the current date) will be on the top.
    1. Infinite Scrolling:
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content.
    1. Hover over function is not active on Events List page.
    1. Events page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/events-list.jpg" width="30%" height="30%">    <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-events-list.jpg" width="10%" height="10%">

### Footer
* **Description:** The footer will contain the Providence Geeks logo/branding, copyright, and contact information
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Show a copyright:
        1. `copyright 2017 Providence Geeks`
        1. Placed at the bottom of the footer, left-aligned.
    1. Providence Geeks Logo is vertically left-aligned in the footer.
    1. Show three Social Networking Services' icons in the footer component:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
            1. On a mobile device it opens the user's native app if available.
    1. Contact Info:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
            1. On a mobile device it opens the user's native app if available.
    1. SNS logos/text orientation:
        1. From left to right, Facebook, Slack, and Twitter.
        1. Collectively and vertically center-aligned on desktop view.
        1. Horizontally oriented.
        1. On mobile screen:
            1. vertically right-aligned.
            1. Vertically oriented.
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1. pop-up dialogue complies with standard tooltip, using `alt` attribute.
        1. Hover over feature is not available on a mobile device.
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. The footer design comply with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/footer.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-footer.jpg" width="10%" height="10%">

### Header
* **Description:** The header will contain the Providence Geeks logo/branding and navigations to three Providence Geeks Social Network pages.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Providence Geeks Logo left-aligned in the header.
        1. On mobile screen, it is center-aligned.    
        1. Clicking on the logo navigates to the landing page.   
    1. Show three Social Networking Services' icons:
        1. Vertically right-aligned in desktop view.
            1. Horizontally oriented.
            1. From left to right: Facebook, Slack, and Twitter.
        1. On mobile screen, vertically center-aligned. 
            1. From top to bottom: Facebook, Slack, and Twitter.           
    1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab.
            1. On a mobile device it opens the user's native app if available.
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
        1.  Hover over feature is not available on a mobile device.
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. The header design comply with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/header.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-header.jpg" width="10%" height="10%">

### Hero Banner
* **Description:** The Hero banner includes gallery image, logo type, logo element, and description
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Banner contains Logo type: “Providence Geeks - Connecting Digital Innovators -”
        1. Logo element (the anchor) is placed below the logo type
        1. Brief description follows the logo element
        1. For now, the description will be the “Mission” content from http://facebook.com/providencegeeks/

        “The goal of Providence Geeks is to help Rhode Island’s digital innovators connect, collaborate, and ultimately make the City-State and its geeks info-technology leaders.”
    
        1. All assets are horizontally and vertically aligned within the component.
        1. Static inner-banner element has 68% opacity
        1. The background image is implemented as a gallery where image changes (rotates) when:
            1. User navigate to another page and return to original page
            1. User closes the tab/window of the browser and revisit the page
            1. User refreshes the browser page
            1. User navigates from the main page to blog details page, then goes back to the original page via:
                1. deeplinked url
                1. browser’s back button
    1. Toggle between navigation assets (Events and Blog) does not trigger the background image to rotate.
    1. The banner design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/hero-banner.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-hero-banner.jpg" width="10%" height="10%">

### Navigation-bar
* **Description:** Navigation bar will contain events and blog assets which the users can toggle between.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Navigation bar is featured directly under the Hero Banner component.
    1. The component is responsive to the browser window and there will be no whitespace when user resizes the browser window.
    1. Navigation tabs:
        1. Tabs are collectively left-aligned.
        1. Events tab: main component will display list of upcoming events via Events API.
        1. Blog tab: main component will display list of blog posts via Posts API.
    1. Selected tab is displayed with text:
        1. In Bold.
        1. Underlined with a bar.
    1. Hover over behavior is not active on Navigation tabs.
    1. Component and all assets should be responsive to the screen size.
    1. The Navigation bar design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/navigation-bar.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-navigation-bar.jpg" width="10%" height="10%">

## Services
Backend services will be available to the application to consume from and to display data on the page.  Technical implementation details can be found [here](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification).

### Blog
At present, will return blog posts made for the website at the endpoint` GET _/api/blog/_` .

### Events
At present, will return a curated list of Meetup.com events at the endpoint `GET _/api/events/_`.# Overview
The goal of Providence Geeks website is ultimately to help bring the Rhode Island tech community together, but providing a central place to find information related to meetup dates, current events, media and content, and anything else that best suits the needs of the community!

**Note:** As this space is intended more to document the actual capabilities and features of the website for users, information specific to the technologies of this project can be found in the [Technical Architecture](https://github.com/ProvidenceGeeks/website-docs/wiki/Technical-Architecture) wiki.

## Features and Capabilities
Continuing in the spirit laid out above, the current development plan for the MVP is to support some basic features for users:
    1. Provide contact information about Providence Geeks (e.g. an about / contact section)
    1. Communicate branding and marketing efforts
    1. Provide [blog posts](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-posts) from the founders to discuss events, plans, etc.
    1. Provide a [blog details](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#blog-details) page to display full blog content
    1. Provide an [events list](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#events-list), sourced from a curated list of Meetup.com groups

## Styleguide
<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/pvd-geeks-styleguide-2017.png" width="50%" height="50%">

### Breakpoints:
* Tablet / Desktop: > 320px
* Mobile: < = 320px

## Common Features
Currently, Favicon is the only common feature to be listed.
### Favicon
* **Description:** Favicon will be displayed throughout the Providence Geeks website.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1.  Shows the Providence Geeks logo in the browser's tab in both pinned and unpinned modes.
    1.  Shows the Providence Geeks logo in the when the site is bookmarked.
    1.  Providence Geeks anchor logo element in Denim theme is used as favicon.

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

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/homepage-events-list.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-homepage-events-list.jpg" width="10%" height="10%">

### Blog Details Page
* **Description:** Blog details page will contain a Hero-banner, Blog contents, Social icons and other sharing methods.
* **Backend Service Dependencies:** [Posts API](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification#posts)
* **Capabilities:**
    1. Hero banner: featured image on the Blog Posts becomes the hero banner image.
        1. Includes Blog title, author, and date.
        1. Collectively center-aligned.
        1. Title is featured at the top.
        1. Author and Date are featured under the title.
        1. Date format: MM/DD/YY
    1. Blog contents are featured below the banner.
        1. On mobile screens, Social icons are featured under the banner.
        1. Blog content is displayed in a single column.
        1. A user scrolls down to read the full contents of the blog.
    1. Blog image - fed via Posts API; location is determined by Content Manager.
        1. Center-aligned within its field.
        1. Caption is featured under the image.
            1. Center-aligned within its field.
            1. Caption fed via Posts API.
    1. Sub-Headline is fed via Posts API.
    1. Share Social Icons:
        1. Icons are located at the left-top by the blog content, vertically oriented.
        1. On mobile screens, horizontally oriented.
    1. Facebook, Twitter, and LinkedIn icons
        1. User clicks on the Facebook, Twitter, and LinkedIn icon in order to share the blog link.
        1. Clicking on either icons will open a new window.
            1. On a mobile device, it opens the user’s native app if available.
        1. Navigates to a user’s Facebook or Twitter accounts to share the blog link.
    1. Clicking on the mail icon will open a new window to open user’s email.
        1. On a mobile device, it opens a the user's default email in the native app if available.
        1. Clicking on Print will open the Printing console to print the blog in PDF format.
            1. Print icon will not be displayed when accessed by a mobile device.
    1. Leave a comment
        1. A user can comment directly on the blog details page.
        1. “Leave a comment” is initially displayed in the comment box.
        1. limits up to 500 characters per comment.
        1. After a user clicks on the "Post" button, comment will be displayed under the Blog contents.
        1. Leave comment form is located at the end of the Blog, followed by “Post” button.
            1. "Post" button is vertically left-aligned within its field.
            1. Comment form will not be visible until the user reaches to the end of the blog.
    1. There will be no hover-over function on the blog details page.
    1. Blog details page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/blog-details.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-blog-details.jpg" width="10%" height="10%">

## Components
These are the various component level, feature specific "building blocks" used throughout the application and referenced in the above Pages section of the Application Design.

### Blog Posts
* **Description:** Blog list will be displayed when user select the “Blog” on the Navigation Bar. It is located under the Navigation bar and above Footer.
* **Backend Service Dependencies:** [Posts API](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification#posts)
* **Capabilities:**
    1. There is no header for Blog Posts component.
    1. Blog posts are displayed in a format of two-row and three-column until reaching “Load More” button.
        1. Columns will remain in three-column format.
        1. On mobile screen, posts will be displayed in three-row and one-column format.
            1. Column will remain in one-column format.
    1. Blog images are static, fed via Posts API.
    1. Each blog field contains an image, title, author, and date.
        1. Title is featured under the images.
        1. Author and date are featured under the tile.
        1. Collectively center-aligned.
        1. Date format: MM/DD/YY
    1. Social icons (Facebook/Twitter) displayed next to the title, author, and date.
        1. Will be vertically right-aligned.
        1. User clicks on the Facebook or Twitter icons in order to share blog link.
        1. Clicking on either icons will open a new pop up window.
            1. On a mobile device, it opens the user's native app if available.
    1. Navigates to a user’s Facebook or Twitter accounts.
    1. Blog summary is located under each blog image.
        1. word limit: 160 characters.
        1. Left-aligned within its field.
        1. Blog summaries are fed via Posts API.
    1. “Read More” and an arrow:
        1. Located at the left-bottom of each blog field.
        1. Clicking on either assets will take to the blog details page.
        1. It will navigate on the same browser page.
    1. Images are center aligned within each blog field.
        1. Clicking on the image will take to the blog details page.
        1. It navigates on the same browser page.
    1. Two rows and three columns of events until the user scrolls to load more contents.
        1. Column will remain three-column view.
    1. Infinite Scrolling:
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content.
    1. Hover-over function is not active on any of the assets on the blog page.
    1. Blogs are listed and ordered chronologically
         1. The most recent post at the top, oldest at the bottom.
    1. Blog page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/blog-posts.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-blog-posts.jpg" width="10%" height="10%">

### Events List
* **Description:** Events will be displayed when user navigates to the Homepage; or when user toggle the Blog List to Events List by selecting “Events” on Navigation Bar. It is located under the
Navigation bar and above Footer.
* **Backend Service Dependencies:** [Events API](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification#events)
* **Capabilities:**
    1. Sub-header:
        1. Is named “Upcoming Events.
        1. Is vertically left-aligned.
        1. List is displayed in two-row and three-column format until the user scrolls to load more contents.
            1. Column will remain in three-row format.
            1. On mobile screen, the list is displayed in three-row and two-column format.
                1. Colum will remain in two-column format.
                1. "Load More" button will not be displayed on mobile screens.
    1. Event images are static fed via events API.
         1. Vertically center-aligned within its field.
    1. Event name is featured at the bottom of the event image; vertically center-aligned.
    1. Clicking on Event Name navigates user to the corresponding event's page in meetup.com.
    1. Event Description:
         1. Featured below the Event image
         1. Word Limit: 160 characters.
         1. Fits to the image width.
         1. Text contents are left-aligned within the field.
         1. The contents are fed via events API.
    1. Date/Time is also fed via Events API.
         1. Featured at the bottom-left of each event.
         1. Vertically left-aligned within its field.
         1. Date format: MM/DD/YY
         1. Time format: HH:mm AM/PM
    1. Share Call-to-Action Social icons:
        1. Featured next to the Date/Time.
        1. Vertically right-aligned.
        1. User clicks on the Facebook or Twitter icons in order to share.
        1. Clicking on either icons will open a new pop up window.
            1. On a mobile device, it opens the user's native app if available.
        1. Navigates to a user’s Facebook or Twitter accounts to share the event's link.
    1. Events are ordered chronologically (determined by Date/Time).
        1. Upcoming events with closer dates (to the current date) will be on the top.
    1. Infinite Scrolling:
        1. When user scrolls at the end of the page, the page will load more blog contents.
        1. If there is no more content to display, it will display the comments.
        1. If no more contents to load, yields no action.
        1. Loader will be displayed when loading the content.
    1. Hover over function is not active on Events List page.
    1. Events page design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/events-list.jpg" width="30%" height="30%">    <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-events-list.jpg" width="10%" height="10%">

### Footer
* **Description:** The footer will contain the Providence Geeks logo/branding, copyright, and contact information
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Show a copyright:
        1. `copyright 2017 Providence Geeks`
        1. Placed at the bottom of the footer, left-aligned.
    1. Providence Geeks Logo is vertically left-aligned in the footer.
    1. Show three Social Networking Services' icons in the footer component:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
            1. On a mobile device it opens the user's native app if available.
    1. Contact Info:
        1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab
            1. On a mobile device it opens the user's native app if available.
    1. SNS logos/text orientation:
        1. From left to right, Facebook, Slack, and Twitter.
        1. Collectively and vertically center-aligned on desktop view.
        1. Horizontally oriented.
        1. On mobile screen:
            1. vertically right-aligned.
            1. Vertically oriented.
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1. pop-up dialogue complies with standard tooltip, using `alt` attribute.
        1. Hover over feature is not available on a mobile device.
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. The footer design comply with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/footer.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-footer.jpg" width="10%" height="10%">

### Header
* **Description:** The header will contain the Providence Geeks logo/branding and navigations to three Providence Geeks Social Network pages.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Providence Geeks Logo left-aligned in the header.
        1. On mobile screen, it is center-aligned.    
        1. Clicking on the logo navigates to the landing page.   
    1. Show three Social Networking Services' icons:
        1. Vertically right-aligned in desktop view.
            1. Horizontally oriented.
            1. From left to right: Facebook, Slack, and Twitter.
        1. On mobile screen, vertically center-aligned. 
            1. From top to bottom: Facebook, Slack, and Twitter.           
    1. Facebook logo icon with link to the Facebook page - navigates to https://www.facebook.com/providencegeeks/ on click.
        1. Slack log icon with links to the Slack page - navigates to https://providenceGeeks.slack.com on click.
        1. Twitter logo icon with link to Twitter profile - navigates to https://twitter.com/providencegeeks on click.
        1. Link will open in a new browser tab.
            1. On a mobile device it opens the user's native app if available.
    1. Hover over each SNS icons displays a pop-up dialogue:
        1. "Like Us" for Facebook icon
        1. "Join Us" for Slack
        1. "Follow Us" for twitter icon
        1.  pop-up dialogue complies with standard tooltip, using `alt` attribute
        1.  Hover over feature is not available on a mobile device.
    1. There will be no visual changes to the SNS logos when each asset is hovered over.
    1. The header design comply with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/header.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-header.jpg" width="10%" height="10%">

### Hero Banner
* **Description:** The Hero banner includes gallery image, logo type, logo element, and description
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Banner contains Logo type: “Providence Geeks - Connecting Digital Innovators -”
        1. Logo element (the anchor) is placed below the logo type
        1. Brief description follows the logo element
        1. For now, the description will be the “Mission” content from http://facebook.com/providencegeeks/

        “The goal of Providence Geeks is to help Rhode Island’s digital innovators connect, collaborate, and ultimately make the City-State and its geeks info-technology leaders.”
    
        1. All assets are horizontally and vertically aligned within the component.
        1. Static inner-banner element has 68% opacity
        1. The background image is implemented as a gallery where image changes (rotates) when:
            1. User navigate to another page and return to original page
            1. User closes the tab/window of the browser and revisit the page
            1. User refreshes the browser page
            1. User navigates from the main page to blog details page, then goes back to the original page via:
                1. deeplinked url
                1. browser’s back button
    1. Toggle between navigation assets (Events and Blog) does not trigger the background image to rotate.
    1. The banner design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
    1. Component and all assets should be responsive to the screen size.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/hero-banner.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-hero-banner.jpg" width="10%" height="10%">

### Navigation-bar
* **Description:** Navigation bar will contain events and blog assets which the users can toggle between.
* **Backend Service Dependencies:** None
* **Capabilities:**
    1. Navigation bar is featured directly under the Hero Banner component.
    1. The component is responsive to the browser window and there will be no whitespace when user resizes the browser window.
    1. Navigation tabs:
        1. Tabs are collectively left-aligned.
        1. Events tab: main component will display list of upcoming events via Events API.
        1. Blog tab: main component will display list of blog posts via Posts API.
    1. Selected tab is displayed with text:
        1. In Bold.
        1. Underlined with a bar.
    1. Hover over behavior is not active on Navigation tabs.
    1. Component and all assets should be responsive to the screen size.
    1. The Navigation bar design complies with the [Styleguide](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design#styleguide) standards.
* **Image:**

<img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/navigation-bar.jpg" width="30%" height="30%">   <img src="https://s3.amazonaws.com/hosted.pvdgeeks.org/wiki/mobile-navigation-bar.jpg" width="10%" height="10%">

## Services
Backend services will be available to the application to consume from and to display data on the page.  Technical implementation details can be found [here](https://github.com/ProvidenceGeeks/website-docs/wiki/API-Specification).

### Blog
At present, will return blog posts made for the website at the endpoint` GET _/api/blog/_` .

### Events
At present, will return a curated list of Meetup.com events at the endpoint `GET _/api/events/_`.