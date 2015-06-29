## Documentation of how local domain and range are used in checking

### QuickGO

QuickGO has two webservices both of which use a closed-world intepretation of local domain and range: If a subject or object class is not known to be a subclass of one of the classes listed in domain and range, then checks will fail.  At the time of writing, these checks use a table to map BFO:

One of these webservices is used by protein2GO to check whether a new annotations in p2GO is valid.  The other is used in loading of existing annotations in to QuickGO.  Anything that fails will not be loaded during a QuickGO build.

TBA: links to doc for webservices

TBA: Link to and documentation of go-upper.obo

### Jenkins

???