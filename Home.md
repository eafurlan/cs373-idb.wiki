# Welcome to the Internet Legislative Database Wiki!

Check us out at [ildb.me](ildb.me)

This site uses the [GovTrack API](https://www.govtrack.us/developers/api) to retrieve information about federal legislators and the bills they sponsor, as well as subjective evaluations of interest when making political decisions. These include consistency ratings for politicians, documentation of campaign funding, and tagging of bills with the issues they address. We also expose an API so that this information can be accessed programatically and incorporated into other websites.

This site was designed by the **SWESquad**, aka:
* Arman Baratifar
* Brian Hodge
* Liz Furlan
* Lan Nguyen
* Oliver Croomes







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