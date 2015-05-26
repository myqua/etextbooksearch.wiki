etextbook search is a Python script that will:

* take the plain text bookstore list and find the ISBNs in there
* match them to another list of ISBNs, presumably DRM-free ebook titles
* cross-reference these using OCLC's x-ISBN service to alternate ISBNs
* spit out a list of matches

A list of features to develop

* read the bookstore list from pdf - perhaps from a directory
* read a group of publishers lists from a directory
* call the xisbn web service and parse the resulting xml data