Currently, our data exists as two different models: Bills and Legislators.

## ***Bills contain the following fields:***

* **ID** - This is the primary key by which bills are accessed in the database. We use the same ID used by GovTrack.

* **Name** - The full name of the bill.

* **Current Status** - The current status of the bill in the legislative process. This field can take a number of values specified by GovTrack, e.g. "passed_bill" and "prov_kill_veto".

* **Bill Type** - Bills belong either to the House or to the Senate, and there are a number of flavors of bills within those classifications as well. A full list of possible values is specified by GovTrack, and they include "house_bill", "senate_bill", and "house_resolution".

* **Sponsors** - A list of Legislators who are either sponsors or co-sponsors of the bill.

## **Legislators contain the following fields:**

* **ID** - This is the primary key by which legislators are accessed in the database. We use the same ID used by GovTrack.

* **First Name** - The legislator's first name.

* **Last Name** - The legislator's last name.

* **Party** - The political party to which the legislator belongs.

* **Description** - A description of the role which the legislator is currently serving, e.g. "Representative for North Carolina's 4th congressional district".

* **Title** - The legislator's official title which should prefix their name, e.g. "Representative" or "Senator".

* **State** - The state that the legislator represents.

* **Birthday** - The legislator's birthday in YYYY-MM-DD format.

* **Twitter** - The legislator's official Twitter handle, if it exists.

* **Youtube** - The legislator's official Youtube username, if it exists.

* **Start Date** - The date on which the legislator officially began serving, in YYYY-MM-DD format.

* **Website** - A link to the legislator's website, if it exists.

* **Sponsored Bills** - A list of bills for which the legislator is either sponsor or co-sponsor.

![UML diagram](http://yuml.me/17790f76)

A UML diagram expressing the Bills and Legislators many-to-many relationship via a Sponsor Bill Association object.

***

### **_A note about SQL relationships:_**
The relationship between Legislators and Bills is a many-to-many relationship. A many-to-many relationship between two classes, A and B, implies that A can have a child list consisting of several B's, and vice versa. In our case, a Legislator can sponsor multiple Bills, and a Bill can be sponsored by multiple Legislators.

SQLAlchemy has two ways of representing this kind of relationship. The first is directly associating a given Bill with a given Legislator via an association table. To express that a Legislator sponsors multiple bills, there would be multiple entries in the association table with the Legislator's primary key, each of them mapping to a different Bill primary key, and vice versa for Bills.

The other way of expressing a many-to-many relationship in SQLAlchemy is using an Association object. In this model, there is a separate class called an Association which handles the relationships between Bills and Legislators. Both Bills and Legislators speak to this Association object in a many-to-one manner. For example, to express that a Legislator sponsors multiple bills, that Legislator communicates with the Association object via one-to-many, and the Association object communicates with a specific Bill via many-to-one. The key benefit of doing this is that it lets us express information _about relationships themselves_. For example, a Legislator is either a sponsor or a co-sponsor or unaffiliated with a given bill. A lack of affiliation is expressed via a lack of a relationship, but whether a Legislator is a sponsor or a co-sponsor requires the ability to express an attribute about the relationship itself, and this is exactly what the Association object enables.
