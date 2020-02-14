# ROAD MAP - BROWSERIUM

### High priority
->->->->->->->->->
* [x] Add generic function for hard wait to the generic functions class.
* [x] Add generic function for fluent wait to the generic functions class. 
* [x] Add generic function for maximize window for browsers to the generic functions class.
* [ ] Add codebase to return desired capabilities as objects to the respective browser driver. Currently desired capabilities needs to be configured in the codebase. Provide the functionality through the module.

### Medium priority
->->->->->->->->->->->->
* [x] Write unit tests using unittest in python.
* [ ] Set up pipeline for Travis CI to run integrations during pull request.
    * [x] Set up Unit tests on Travis CI
    * [ ] Set up Functional tests on Travis CI 

* [x] Write bash script for release cycle to release version of the module on PyPi.
* [x] Test run bash script to deploy a release automatically.
* [x] Use instantiation of objects over inheritance for better code optimisation.

### Low priority
->->->->->->->->->
* [x] Remove the functionality to support for phantomjs.
* [x] Remove documentation to support phantomjs from the README file as well.
* [x] Release notes to be documented this time when making a major release to the module.

### Orchestration

->->->->->->->->->->->

### High priority (This would be altogether a different project setup)
* [x] Install docker locally.
* [ ] Make browserium as a part of the orchestration process.
* [ ] Code would be present on local and the trigger would be placed in to run the respective programs on a docker engine

### Backlog

->->->->->->
* [ ] Provide module support for windows as well. (If possible)

### Release deadline

->->->->->->->->->->->->->
* [x] December - 2018