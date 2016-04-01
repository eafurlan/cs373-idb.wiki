##Tools Overview

This section contains an overview of the various tools and technologies used in our project, along with links to the sites of each of those tools.

**Organizational and Infrastructure Tools**

[Slack](https://slack.com/) - A team messaging and organizational app. Used to post information that everyone in the group needs access to, including brainstorming about project ideas, information about meeting times, and progress reports. Slack also has really useful integration with GitHub, Travis CI, and Google Calendar.

[Git](http://www.git-scm.com/) & [GitHub](https://github.com/) - A site for hosting Git repositories. The source code for our site is located [here](https://github.com/eafurlan/cs373-idb/). We use Git for version control, including branching, merging, and issue tracking.

[Travis CI](https://travis-ci.com/) - A site for managing continuous integration and ensuring build quality. Travis CI has a very handy plugin for GitHub - whenever we push an update to our GitHub, Travis automatically starts a new build. This way, we're notified as soon as possible if a new update breaks the build.

[Google Calendar](https://calendar.google.com/) - Google Calendar is a straightforward calendar app, used to schedule team meetings. Especially useful because of its Slack plugin - automatically posts in the #logistics Slack channel to remind team members of when meetings are.

[pydoc](http://pydoc.org/”) - pydoc is a quick and easy way to document python code. This tool helped us create an html file with a summary of all our classes and functions.

**Front-end Tools**
These are described in depth below, so here we'll just include links.
[Angular.js](https://angularjs.org/)
[jQuery](https://jquery.com/)
[Bootstrap](http://getbootstrap.com/)

**Back-end Tools**
Again, these are described below, so here we just include links for each of the technologies.
[Flask](http://flask.pocoo.org/)
[SQLAlchemy](http://www.sqlalchemy.org/)
[Docker](http://www.docker.com/)
[Carina](https://getcarina.com/)
[Python UnitTest](https://docs.python.org/2/library/unittest.html)
[Requests](http://docs.python-requests.org/)

**Modeling Tools**

These tools were used to make diagrams and models:

[APIary](http://apiary.io/) - This was used to model and document our future restful API

[yUML](http://yuml.me/) - We created a UML diagram with this tool, modeling our classes (namely People and Bills), their multiplicity, and the associations between them.

## Front-end Tools

The front-end design of our website is organized into several layers of html, css, scripts, and the flask framework.  

Our html pages are formatted as templates, hosted on Flask. They are based off one base file, and all changing content is added in blocks to that page. From this base, we made the splash page, which uses a looping video in the background (used with permission from Chris Heald: https://vimeo.com/62124658). This page also displays our navbar, which is implemented with an Angular ng-controller.

Next come the grid pages, for Members of Congress and Bills, that show a table of three example elements. These tables were make clickable with a jQuery function based on the "clickable-row" class designation (found in clickable.js), and were made sortable through an AngularJS (found in sortBills.js). This script creates an Angular module (sortApp) and a controller (mainController), and uses a JSON style list of bills and their information, gleamed from govtrack.us 's API. Angular "rolls in" each row of data, and rearranges the rows based on which headers are clicked. The same process is used for the Members of Congress page and table, instead using the sortPeople.js Angular script.

Six individual pages with example people or bills were also made. These are also created with templates, that scrape JSON data to fill in the necessary fields, and add a picture for people. Those elements that are linkable (link to a bill's full text, congress member's website, youtube, or twitter) are links. 

Throughout all of these pages, several Bootstrap components are utilized. Bootstrap's navbar is the basis for the current navbar's design and styling. Another navbar (which happens to be transparent) was used for the sticky footer seen at the bottom of each page (the SWESquad link, that directs users to the About Us page). Bootstrap's table CSS specifications created the table's styling (although the content is added dynamically). The table is also responsive, becoming an independently scrollable unit when viewed on small screens and mobile devices. Bootstrap's grid system was also utilized in the layout of each individual Member of Congress page, to space legislators' images and information.

The last piece of the flask framework is routing. Our views.py folder is several functions, each with flask-specific decorators, used to render individual pages based on several different urls. For example, to get to the splash page, one can specify "ildb.me" or "ildb.me/index" or "ildb.me/index.html"; all render the same page.

## Back-end Tools

The application itself is written in Python, using Flask. The database layer, which has not yet been implemented, will use PostgreSQL. SQLAlchemy is used to let us speak SQL without writing SQL queries manually. SQLAlchemy requires models so that it can serialize objects into SQL and vice-versa; those models are described below.