All tests are run using python's builtin unittest framework.
To run these tests make sure that the docker server is up and running and the ildb_test database has been created. 

## TestQuery Suite

All unit tests in this suite are to test the basic functionality of querying a database. This includes
* testing unit schemas and models
* testing relations between models
* testing operations on those models and relations

## Continuous Integration ##

Running tests using a continuous integration server provides a good way to make sure that each member of the team is making commits that will still allow the project to build properly. In our case, we used [Travis CI](https://travis-ci.com/). One of the great things about Travis CI is that it has the ability to integrate with Github. It automatically runs tests for each commit that it detects.

 