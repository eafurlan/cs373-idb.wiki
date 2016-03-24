# Welcome to the Internet Legislative Database Wiki!

This site uses the [GovTrack API](https://www.govtrack.us/developers/api) to retrieve information about federal legislators and the bills they sponsor. We also expose an API so that this information can be accessed programatically.

This site was designed by the **SWESquad**, aka:
* Arman Baratifar
* Brian Hodge
* Liz Furlan
* Lan Nguyen
* Oliver Croomes

## Introduction and Use Cases

Our project is a collection of current legislators and the bills that they have sponsored or cosponsored. With this information, one can see how effective a legislator is (by looking at the number, age, and state of the bills he or she wrote), who supports a specific initiative, the state of bills in both the Senate and the House of Representatives, and other such data.

With this information publicly available, we hope to make it easier to "check the record" of legislators, to verify their effectiveness and any claims made on the campaign trail. A user can also search for bills dealing with a particular topic, and see which Senators and Representatives support or oppose various laws and proposals dealing with that topic. We feel that the ability for average voters to access this information is incredibly important in a democracy, especially now (during an election year).

## Design and API

## Front-end Tools

The front-end design of our website is organized into several layers of html, css, scripts, and the flask framework.  

Our html pages are formatted as templates, hosted on Flask. They are based off one base file, and all changing content is added in blocks to that page. From this base, we made the splash page, which uses a looping video in the background (used with permission from Chris Heald: https://vimeo.com/62124658). This page also displays our navbar, which is implemented with flask's Flask-Nav library to change which tab is active.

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

## Hosting

**Server Software**

The HTML pages are currently served using the render_template function in Flask. All pages currently display static content, but will later be updated to accept data from the back-end.

**Host**

This app is hosted in a containerized environment using Carina by Rackspace. The container image is uploaded to Docker Hub, so that it can be pulled onto the Carina server for hosting.

