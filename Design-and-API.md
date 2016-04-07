Since our project is still in the early stages, the design is still pretty simple. As a result, the API we've developed so far is also fairly straight-forward, and is certainly subject to changing as we move forward. Here, we'll keep an up-to-date description of the API.

_GET request: /api/legislators{?limit}_
Returns a list of all Legislators in the database. There is an optional limit argument where the number of legislators to return can be specified.

_GET request: /api/legislators/{legislator_id}_
Returns a particular Legislator object corresponding to the given legislator_id. Returns a json object with a message attribute whose value is an error message.

_GET request: /api/bills{?limit}_
Returns a list of all Bills in the database. There is an optional limit argument where the number of bills to return can be specified.

_GET request: /api/bills/{bill_id}_
Returns a particular Bill object corresponding to the given legislator_id. Returns a json object with a message attribute whose value is an error message/
