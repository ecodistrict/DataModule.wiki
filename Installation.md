L'uploadModule consist into a simple webservice capable to convert CSV data (defined by the templates project) and to store them into the distante Ecodistr-ict database.

# Installation

## Install and configure a postres/postgis database:

[postgres](https://wiki.postgresql.org/wiki/Detailed_installation_guides)

[postgis](http://postgis.net/install/) 

Eventually, set or create a database for each project.

* On ./data/scripts/scripts/Warsaw, run the 3 scripts files.
There will create the public tables necessary for the data management.

## Deploy the script

ECODISTRICT
Create user CSTB and add it to sudoers group
$ sudo adduser cstb
-> answer all question (you can skip all after the pass question)
$ sudo adduser cstb sudo

Follow django-nginx-unicorn-postgres-server tutorial in tipsandTricks in Gitlab
and the git tutorial for the hook post-update in git

Install Tornado framework
$ sudo pip install tornado

Nginx with this conf :
https://github.com/richstoner/tornado-application-framework/blob/master/config/nginx.conf

Or follow:
[Tornado](http://www.tornadoweb.org/en/stable/guide/running.html)


* Install the python script module.
* launch it using the right parameter for postgres connection :

* Deploy it on the server  as a tornado webService.
Pass the right parameter to the UploadScript.py file for the database connection 
--host <host> --dbname <database name> --user <user> --password <password> --port <port> --filename <filename>')
          

## Python package requirements

Python 2.7 (for posgres connection reason, python 3 was set aside)

You could run requirements.txt ou install the différents packages:

* backports-abc==0.4
* certifi==2016.8.31
* future==0.15.2
* pefile==2016.3.28
* psycopg2==2.6.2
* singledispatch==3.4.0.3
* six==1.10.0
* tornado==4.4.1
* wheel==0.24.0


