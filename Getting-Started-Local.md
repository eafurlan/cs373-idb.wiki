To setup the dev environment for our project, it's best to take a couple of steps to setup for deployment. 
These steps include:
* A Travis CI account
* A Python3 environment
* A Python3 package manager
* A Carina Account
* The Docker program
* A github account
* A git installation

## Setting up the code environment

***
First do 

    sudo apt-get install git
    git clone https://github.com/eafurlan/cs373-idb.git


to install the git environment and clone or copy the repo to your local directory. After you have cloned the repo do


    sudo apt-get install python3
    sudo apt-get install pip-python3

Which installs python3 and the python package manager. If you're on a UTCS lab computer, you don't need to worry about this as they do come pre-installed. However, if you are running Ubuntu 14.04 or if you are accustomed to using programs spanning multiple versions of python it would be wise to also use pyvenv to setup an appropriate environment. In our case we did

     pyvenv-3.5 ILDB_PYTHON  
     source ILDB_PYTHON/bin/activate  
     echo $(!!) >> ~/.bashrc`  

Which puts you in an empty python project just for this particular project where you are free to install any packages without fear of collision with other packages.

After installing those programs, you have to install the python dependencies needed to run the project. To do that run
    pip install -U -r requirements.txt 

Which will install 

    Flask~=0.10 - the web backend framework we use to create routes 
    Flask-Script~=2.0 - dependency for Flask
    Flask-SQLAlchemy~=2.0 - used so we don't have to write ugly SQL syntax if we don't want to.
    PyMySQL~=0.6 - dependency for using SQL alchemy for 
    gunicorn~=19.3 - webserver to keep docker from dying on us
    flask-restful~=0.3.5 - used to create a restful API and restful API endpoints

To get get a good feel for interacting and using the project run 
    
    python3

and copy the following into the IDLE ( the python program you just ran ) 
    
    import unittest
    import sys

    from sqlalchemy import create_engine
    from sqlalchemy.orm import sessionmaker, relationship

    from models import *

    engine = create_engine('sqlite:///:memory:')

    Session = sessionmaker(bind=engine)
    session = Session()
    Base.metadata.drop_all(engine)
    Base.metadata.create_all(engine)

This bit of code imports all that you need to setup a LOCAL instance of the database that you can query against ( create data, delete data, view it, etc.). A quick glance through the models.py file shows what models are available for use. Tests.py shows good examples of code to write. For example...

                 test_bill = Bill(id=3)                                                              
                 session.add(test_bill)                                                              
                 session.commit()                                                                    
                                                                                                     
                 cur_bill = session.query(Bill).filter_by(id=3).first()                              
                 cur_bill                                              
                                                                                                     
                 session.delete(cur_bill) 

Creates a bill with all empty attributes except for the id, queues that bill to be added to the database table, then adds it. Then you create a query for all Bills with an id of 3 and get the first bill which meets that criteria. Then you type the name of the cur bill to see the representation as a string. Then you delete it.

