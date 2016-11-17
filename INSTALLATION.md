L'uploadModule consist into a simple webservice capable to convert CSV data (defined by the templates project) and to store them into the distante Ecodistr-ict database.

# Installation

## Install and configure a postres/postgis database:

[postgres](https://wiki.postgresql.org/wiki/Detailed_installation_guides)

[postgis](http://postgis.net/install/) 

Eventually, set or create a database for each project.

* On ./data/scripts/scripts/Warsaw, run the 3 scripts files.
There will create the public tables necessary for the data management.

## Deploy the script

http://www.tornadoweb.org/en/stable/guide/running.html
* Install the python script module.

* Deploy it on the server  as a tornado webService.



