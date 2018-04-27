Swiftype is the service that powers site search on both the .gov site and BCPL.

## How it Works

We interact with Swiftype through the .gov and BCPL web services. Their [API documentation](https://swiftype.com/documentation/site-search/overview) is pretty good, and overall the system is easy to deal with. 

In short, we:

1. Send a request to our web service.
1. Get back results from Swiftype through the web service.
1. Populate the results via JS and Handlebars templates.

One important thing to note is that the Search Results pages have their own JS modules which manage the bulk of the search logic. In both projects, you can find those in the page-specific JS files.