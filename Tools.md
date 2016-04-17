##Tools Overview

This section contains an overview of the various tools and technologies used in our project, along with links to the sites of each of those tools.

**Organizational and Infrastructure Tools**

[Slack](https://slack.com/) - A team messaging and organizational app. Used to post information that everyone in the group needs access to, including brainstorming about project ideas, information about meeting times, and progress reports. Slack also has really useful integration with GitHub, Travis CI, and Google Calendar.

[Git](http://www.git-scm.com/) & [GitHub](https://github.com/) - A site for hosting Git repositories. The source code for our site is located [here](https://github.com/eafurlan/cs373-idb/). We use Git for version control, including branching, merging, and issue tracking.

[Travis CI](https://travis-ci.com/) - A site for managing continuous integration and ensuring build quality. Travis CI has a very handy plugin for GitHub - whenever we push an update to our GitHub, Travis automatically starts a new build. This way, we're notified as soon as possible if a new update breaks the build.

[Google Calendar](https://calendar.google.com/) - Google Calendar is a straightforward calendar app, used to schedule team meetings. Especially useful because of its Slack plugin - automatically posts in the #logistics Slack channel to remind team members of when meetings are.

[pydoc](http://pydoc.org/”) - pydoc is a quick and easy way to document python code. This tool helped us create an html file with a summary of all our classes and functions.

**Modeling Tools**

These tools were used to make diagrams and models:

[APIary](http://apiary.io/) - This was used to model and document our future restful API

[yUML](http://yuml.me/) - We created a UML diagram with this tool, modeling our classes (namely People and Bills), their multiplicity, and the associations between them.

## Front-end Tools

These are described in depth below, so here we'll just include links.
[Angular.js](https://angularjs.org/)
[jQuery](https://jquery.com/)
[Bootstrap](http://getbootstrap.com/)
[dirPagination.js](https://github.com/michaelbromley/angularUtils-pagination)

The front-end design of our website is organized into several layers of html, css, scripts, and the flask framework.  

Our html pages are formatted as templates, hosted on Flask. They are based off one base file, and all changing content is added in blocks to that page. From this base, we made the splash page, which uses a looping video in the background (used with permission from Chris Heald: https://vimeo.com/62124658). This page also displays our navbar, which is implemented with an Angular ng-controller.

Next come the table pages, for Members of Congress and Bills, that show a table of all the elements.

To make the table fully functional, AngularJS, jQuery, and the [dirPagination.js](https://github.com/michaelbromley/angularUtils-pagination) plugin (made by [michaelbromley](https://github.com/michaelbromley)) are used. First, the table is filterable. An angular “ng-model” tag of “search” links the search bar to the table, and the “filter:search” tag shows only those rows in the table that match the search terms used (matched to any field in the row).

Additionally, the table is sortable by column. Each table header cell includes an “ng-click” tag that calls a function (“sort()”). This function, defined in sortBills.js and sortPeople.js, sets variables for what key is used to sort the rows, and whether or not the data is sorted in reverse order.  These scripts each create an Angular module (sortApp) and a controller (mainController), and load from our API a list of bills/legislators and their information. Angular  rearranges the rows based on which headers are clicked.

Angular is necessary to all the data, as opposed to just a few rows. We use their “ng-repeat” functionality (later subsumed by “dir-paginate”) to add each row of the data set. The data for each lesislator or bill is from scraped JSON data a picture for legislators is also added. Those elements that are linkable (link to a bill's full text, congress member's website, youtube, or twitter) are links. 

Pagination requires an AngularJS plugin, [dirPagination.js](https://github.com/michaelbromley/angularUtils-pagination) for robust functionality. This module uses the “dir-paginate” tag instead of “ng-repeat” to load all the rows of the table. It uses an additional “dir-pagination-controls” tag to add the navigation bar under the table.

With all these changes, our previous clickability functionality was lost. The tables were originally make clickable with a jQuery function based on the "clickable-row" class designation (found in clickable.js), but with Angular, we cannot load variables within tags. (I.e. data-href= “bills/{{roll.id}}”) So, after several iterations, we discovered Angular's “ng-click” directive, that can call a function, and used that to load a new page. 

Within this function, we can access the current bill or legislator with the “this” keyword. But, Angular's method of changing the url added a “#” to the path on certain browsers. To avoid that, we configure our Angular module to set html5 mode to true. Even after that, Angular's mechanism for changing the url _does not reload the page_. We tried several Angular and jQuery specific reload methods, to no avail. Finally, we settled on changing the url and loading the page with jQuery. 

Through this process, we learned about some of Angular's limitations in this section, namely its fragility with dynamic links, and its poor support for changing pages, and learned how to work around them with a mix of careful coding and using other libraries. 

Each Legislator and Bill page uses a template that utilizes the data brought in by Angular. These pages, like all our pages, consist of a block of content loaded into a main template html page. 

Our About Us page uses a similar schema, but each member of the team has their own template, and these are loaded into the about.html page using Flask's ability to include logical statements. 

Throughout all of these pages, several Bootstrap components are utilized. Bootstrap's navbar is the basis for the current navbar's design and styling. Another navbar (which happens to be transparent) was used for the sticky footer seen at the bottom of each page (the SWESquad link, that directs users to the About Us page). Bootstrap's table CSS specifications created the table's styling (although the content is added dynamically). The table is also responsive, becoming an independently scrollable unit when viewed on small screens and mobile devices. Bootstrap's grid system was also utilized in the layout of each individual Member of Congress page, to space legislators' images and information.

The last piece of the flask framework is routing. Our views.py folder is several functions, each with flask-specific decorators, used to render individual pages based on several different urls. For example, to get to the splash page, one can specify "ildb.me" or "ildb.me/index" or "ildb.me/index.html"; all render the same page.

## Back-end Tools

**Back-end Tools**
Again, these are described below, and in other sections, so here we just include links for each of the technologies.
[Flask](http://flask.pocoo.org/)
[SQLAlchemy](http://www.sqlalchemy.org/)
[Docker](http://www.docker.com/)
[Carina](https://getcarina.com/)
[Python UnitTest](https://docs.python.org/2/library/unittest.html)
[Requests](http://docs.python-requests.org/)

The application itself is written in Python, using Flask. The database layer, which has not yet been implemented, will use PostgreSQL. SQLAlchemy is used to let us speak SQL without writing SQL queries manually. SQLAlchemy requires models so that it can serialize objects into SQL and vice-versa; those models are described below.

## Embedding-Media Services
Most media was embedded using links. The photos of legislators were from the [govtrack website](https://www.govtrack.us/data/photos/) using govtrack's ids for the legislators. The twitter feed was embedded using their custom script and setting the `data-screen-name` attribute to their twitter username. In this way, twitter feeds could be dynamically embedded into each legislator's page. 