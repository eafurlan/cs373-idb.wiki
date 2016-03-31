# Welcome to the Internet Legislative Database Wiki!

Check us out at [ildb.me](ildb.me)

This site uses the [GovTrack API](https://www.govtrack.us/developers/api) to retrieve information about federal legislators and the bills they sponsor, as well as subjective evaluations of interest when making political decisions. These include consistency ratings for politicians, documentation of campaign funding, and tagging of bills with the issues they address. We also expose an API so that this information can be accessed programatically and incorporated into other websites.

This site was designed by the **SWESquad**, aka:
* Arman Baratifar
* Brian Hodge
* Liz Furlan
* Lan Nguyen
* Oliver Croomes

## Introduction and Use Cases

Our project is a collection of current legislators and the bills that they have sponsored or cosponsored. With this information, one can see how effective a legislator is (by looking at the number, age, and state of the bills he or she wrote), who supports a specific initiative, the state of bills in both the Senate and the House of Representatives, and other such data.

With this information publicly available, we hope to make it easier to "check the record" of legislators, to verify their effectiveness and any claims made on the campaign trail. A user can also search for bills dealing with a particular topic, and see which Senators and Representatives support or oppose various laws and proposals dealing with that topic. We feel that the ability for average voters to access this information is incredibly important in a democracy, especially now (during an election year).

The goal of our project is to aggregate data on legislators and the bills they work on from multiple online sources. We strongly believe that a well-informed, knowledgeable, and thoughtful electorate is key to a functioning democracy, and further believe that technology can and should play an essential role in fostering those qualities.

We believe that the majority of American voters are not being exposed to the information they really need to make informed electoral decisions. [According to the American Press Institute](https://www.americanpressinstitute.org/publications/reports/survey-research/how-americans-get-news/), almost 90% of Americans get at least some of their news from television news networks; however, a growing percentage of Americans (almost 70%) are also getting their news from the Internet. With the proliferation of technology, we only expect that number to grow, and while we can't effect change in the way television news media presents its information, we can certainly create our own information stores accessible online -- this is what we are trying to do here.

There are two flavors of information about politicians in which we're interested. 

The first is boilerplate information, completely cut-and-dry and indisputable. This includes things like the politician's name, their role, what state they represent, their party, their voting record, their Twitter handle, etc. This information is undoubtedly important, but is woefully insufficient in deciding whether a candidate holds ideals consistent with your own, for a number of reasons: bills are misleadingly named, parties contain ideological spectra, and legislators may not always vote in a way that's consistent with their ideology.

What we really need are subjective evaluations of legislators' ideologies, consistency, and policy positions. To achieve this, we will aggregate subjective legislator evaluations from a number of non-partisan sources. These include [Project Vote Smart](http://votesmart.org/), a UT organization which rates the "political courage" of candidates, which is a measure of how their voting record lines up with their supposed ideology and policy positions; [Open Secrets](https://www.opensecrets.org/), which documents the contributions that legislators receive while campaigning; and [Political Party Time](http://politicalpartytime.org/), which reports the fundraisers and "insider events" that legislators are attending. Again, our goal is to be as non-partisan as possible; we just want to report information and let voters decide how to interpret it. If a legislator is deeply indebted to the NRA for campaign funding, someone who supports gun rights may find this to be a positive thing, whereas someone who supports gun control may find it to be a negative. Either way, being well-informed in a way that standard-issue boilerplate information doesn't enable is absolutely crucial.

**Use Case**
We want to create a one-stop-shop for seeing all relevant information about a legislator or about a bill. For legislators, this includes showing consistency scores, campaign contributions, and fundraising activity. For bills, it means de-obfuscating the legislative jargon and showing how a bill errs on certain issues, and what all it actually includes. Someone visiting our site is looking to make an informed political decision, and we're here to make that as easy as possible for them.

## Design and API

Since our project is still in the early stages, the design is still pretty simple. As a result, the API we've developed so far is also fairly straight-forward, and is certainly subject to changing as we move forward. Here, we'll keep an up-to-date description of the API.

_GET request: /legislators_
Returns a list of all Legislators in the database.

_GET request: /legislators/{legislator_id}_
Returns a particular Legislator object corresponding to the given legislator_id. Returns an error code (404: Not found) if the legislator_id doesn't exist in the database.

_GET request: /bills_
Returns a list of all Bills in the database.

_GET request: /bills/{bill_id}_
Returns a particular Bill object corresponding to the given legislator_id. Returns an error code (404: Not found) if the bill_id doesn't exist in the database.

## Tools Overview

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
[JQuery](https://jquery.com/)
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

### Models

Currently, our data exists as two different models: Bills and Legislators.

***Bills contain the following fields:***

**ID** - This is the primary key by which bills are accessed in the database. We use the same ID used by GovTrack.

**Name** - The full name of the bill.

**Current Status** - The current status of the bill in the legislative process. This field can take a number of values specified by GovTrack, e.g. "passed_bill" and "prov_kill_veto".

**Bill Type** - Bills belong either to the House or to the Senate, and there are a number of flavors of bills within those classifications as well. A full list of possible values is specified by GovTrack, and they include "house_bill", "senate_bill", and "house_resolution".

**Sponsors** - A list of Legislators who are either sponsors or co-sponsors of the bill.

**Legislators contain the following fields:**

**ID** - This is the primary key by which legislators are accessed in the database. We use the same ID used by GovTrack.

**First Name** - The legislator's first name.

**Last Name** - The legislator's last name.

**Party** - The political party to which the legislator belongs.

**Description** - A description of the role which the legislator is currently serving, e.g. "Representative for North Carolina's 4th congressional district".

**Title** - The legislator's official title which should prefix their name, e.g. "Representative" or "Senator".

**State** - The state that the legislator represents.

**Birthday** - The legislator's birthday in YYYY-MM-DD format.

**Twitter** - The legislator's official Twitter handle, if it exists.

**Youtube** - The legislator's official Youtube username, if it exists.

**Start Date** - The date on which the legislator officially began serving, in YYYY-MM-DD format.

**Website** - A link to the legislator's website, if it exists.

**Sponsored Bills** - A list of bills for which the legislator is either sponsor or co-sponsor.

![UML diagram](http://yuml.me/34648574)

A UML diagram expressing the Bills and Legislators many-to-many relationship.

**_A note about SQL relationships:_**
The relationship between Legislators and Bills is a many-to-many relationship. A many-to-many relationship between two classes, A and B, implies that A can have a child list consisting of several B's, and vice versa. In our case, a Legislator can sponsor multiple Bills, and a Bill can be sponsored by multiple Legislators.

SQLAlchemy has two ways of representing this kind of relationship. The first is directly associating a given Bill with a given Legislator via an association table. To express that a Legislator sponsors multiple bills, there would be multiple entries in the association table with the Legislator's primary key, each of them mapping to a different Bill primary key, and vice versa for Bills.

The other way of expressing a many-to-many relationship in SQLAlchemy is using an Association object. In this model, there is a separate class called an Association which handles the relationships between Bills and Legislators. Both Bills and Legislators speak to this Association object in a many-to-one manner. For example, to express that a Legislator sponsors multiple bills, that Legislator communicates with the Association object via one-to-many, and the Association object communicates with a specific Bill via many-to-one. The key benefit of doing this is that it lets us express information _about relationships themselves_. For example, a Legislator is either a sponsor or a co-sponsor or unaffiliated with a given bill. A lack of affiliation is expressed via a lack of a relationship, but whether a Legislator is a sponsor or a co-sponsor requires the ability to express an attribute about the relationship itself, and this is exactly what the Association object enables.

## Hosting

**Server Software**

The HTML pages are currently served using the render_template function in Flask. All pages currently display static content, but will later be updated to accept data from the back-end.

**Host**

This app is hosted in a containerized environment using Carina by Rackspace. The container image is uploaded to Docker Hub, so that it can be pulled onto the Carina server for hosting.

**Hosting Instructions**

A Dockerfile is required so that docker will know how to build the image. The Dockerfile should define a base environment, as well as any required packages. Explicit syntax can be found [here](https://www.digitalocean.com/community/tutorials/docker-explained-using-dockerfiles-to-automate-building-of-images). 

Connecting to Carina is as simple as downloading an access file for your cluster and sourcing the environment variables. See [this Carina tutorial](https://getcarina.com/docs/getting-started/getting-started-on-carina/) for more info.

Once connected to the cluster, your generated image can be deployed.

**_A note on the Carina container environment:_**

To date, the majority of cloud systems have focused on scalability and portability, which is reasonable - if the goal is to sell cloud computing power to businesses and users, you want your cloud to be able to support as many users simultaneously as possible, and to be fairly agnostic to the kind of things your users are trying to run. To these ends, virtualization was used, which is to say, virtual machines were deployed on the servers, and the user applications were run on those virtual machines.

Carina eschews this virtualization paradigm in favor of a leaner, "bare metal" method. Rather than running on top of a guest OS, user applications are run at the systems level directly on top of the "bare metal" of the server. As Rackspace, the developer of Carina, points out, this avoids having to pay the "hypervisor tax," which is the performance drop that comes as a result of running applications in a virtualized environment. Our specific application is not performance-intensive or IO-bound enough to _require_ this kind of deployment, but the principle itself is sound, and given that we'll be pulling data from several different APIs into our database and querying the database frequently, it's possible that this performance boost might become important to us later on.