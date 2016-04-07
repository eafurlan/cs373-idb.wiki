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