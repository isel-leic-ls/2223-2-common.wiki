## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Paging ###

All Web API `GET` operations that return a sequence should support _paging_, i.e., the ability to return a subsequence from the overall sequence.
This paging is defined by two parameters:

* `limit` - length of the subsequence to return.
* `skip` - start position of the subsequence to return.

For example, the request `GET /boards?skip=6&limit=3` returns the `boards` subsequence starting at the seventh user and ending on the ninth user.

### Additional Operations ###
 
* Get the list with the users of a board.

* Delete a card

* Delete a list

* Update the move card operation to receive the following parameters:

  * `lid` - the destination list identifier.
  * `cix` - the new index for the card in the destination list.
 
### Single Page Application

The main requirement for the second phase is the delivery of a [Single Page Application (SPA)](https://developer.mozilla.org/en-US/docs/Glossary/SPA) to provide a Web User Interface to the `GET` operations developed in the first phase.

In this repository there are two examples of simple Single Page Applications:
1. [A simple one](https://github.com/isel-leic-ls/2223-2-common/tree/main/static-content/spasimple)
2. [One more complete using a router](https://github.com/isel-leic-ls/2223-2-common/tree/main/static-content/sparouter)

To see these two examples working, you must launch the HTTPServer application on `file pt.isel.ls.http.HttpServer.kt` and go to the following URI on your web browser: `http://localhost:9000/`

Note that the routes in `file pt.isel.ls.http.HttpServer.kt` have been updated.

Create HTML views that contain links to ensure the navigability defined in the following graph, changes to the graph should be discuss with the teacher:

![Link graph](https://docs.google.com/drawings/d/e/2PACX-1vSSt3hqGvfeLt9MSGviHW3TKI0PM5lijv23uFK-vXsjYtXkiTU1CHRDEffL3JncdYSSH9UwmnKIRn64/pub?w=1119&h=211)

(Click [here](https://docs.google.com/drawings/d/e/2PACX-1vSSt3hqGvfeLt9MSGviHW3TKI0PM5lijv23uFK-vXsjYtXkiTU1CHRDEffL3JncdYSSH9UwmnKIRn64/pub?w=1119&h=211) for a bigger picture)



## Report ##

The technical report created for phase 1 should be updated and/or extended with the relevant technical information.
The sections developed for phase 1 can be improved or changed.
There should **not** be a separate report for phase 2.
The goal is to have a single report, updated through all the project phases.

There isn't any template for phase 2.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (April 23), through the creation of the 0.2.0 tag on the group´s GitHub repository.
