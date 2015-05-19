etextbook search is a Python script that will:

* take the plain text bookstore list and find the ISBNs in there
* match them to another list of ISBNs, presumably DRM-free ebook titles
* cross-reference these using OCLC's x-ISBN service to alternate ISBNs
* spit out a list of matches

Let's look at the history