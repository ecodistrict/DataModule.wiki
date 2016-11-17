# Template

First, create or update the excel templates files (or create new ones). 
You'll need one sheet by element (building, spaces, water, district...).

In the first line you should define the object type. Thi type will be the name of the table that is on the database.
A1:Type  A2:"table (object) name". For exemple
Type | district

The B row is used to defined table colum name (energy, consumption, etc...). Each name is unique, should have less than 64 caracters and avoid special caracters. By convention, we should also use camelCase standard.

**Remarque:** Please check that other modules don't already define a variable for an element to avoid parameter duplication.


# Script

When every parteners on the project are ok with new object fields, you should define an sql script to add the right fields into the database. You could find exemples on ./data/scripts. Please not that the UPDATE command should be use if you want to edit already existing tables while the CREATE should be use for new tables.


