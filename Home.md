# UPLOAD MODULE

L'upload module is composed in two parts.

## BDD

A spatiale database(posgres/posgis) who is used to store and retrieve attribute/geometry data.
The standard geometry format used is the WKT (LOD 0 only) in WGS84. The ones for attributes are defined into the differents upload tempates of the project. 

Each case and variant studies have their owns data.


## DataUpload service

This is a python script that can open a webpage that display and authorized a file selection, a button to launch the upload and a text result status.
It is alos capable of checking and to upload a well-defined / filled csv tempate file to store them into the right database fields.


