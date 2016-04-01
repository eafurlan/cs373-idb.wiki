Since our project is still in the early stages, the design is still pretty simple. As a result, the API we've developed so far is also fairly straight-forward, and is certainly subject to changing as we move forward. Here, we'll keep an up-to-date description of the API.

_GET request: /legislators_
Returns a list of all Legislators in the database.

_GET request: /legislators/{legislator_id}_
Returns a particular Legislator object corresponding to the given legislator_id. Returns an error code (404: Not found) if the legislator_id doesn't exist in the database.

_GET request: /bills_
Returns a list of all Bills in the database.

_GET request: /bills/{bill_id}_
Returns a particular Bill object corresponding to the given legislator_id. Returns an error code (404: Not found) if the bill_id doesn't exist in the database.
