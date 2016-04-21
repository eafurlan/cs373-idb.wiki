# API   
Rather than using Flask alone to implement our API, we used [Flask-RESTful](http://flask-restful.readthedocs.org/en/latest/) which is an extension of Flask that streamlines the development of RESTful APIs. With Flask alone, the routing decorator requires the type of HTTP request to be specified. With Flask-RESTful, a class resource is defined with type of HTTP requests as methods of the class.

_GET request: /api/legislators{?limit}_
Returns a list of all Legislators in the database. There is an optional limit argument where the number of legislators to return can be specified.

_GET request: /api/legislators/{legislator_id}_
Returns a particular Legislator object corresponding to the given legislator_id. Returns a json object with a message attribute whose value is an error message.

_GET request: /api/bills{?limit}_
Returns a list of all Bills in the database. There is an optional limit argument where the number of bills to return can be specified.

_GET request: /api/bills/{bill_id}_
Returns a particular Bill object corresponding to the given legislator_id. Returns a json object with a message attribute whose value is an error message/

# Search  
