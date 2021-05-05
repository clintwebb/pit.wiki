# Installation

## Direct Install

We will probably create a script which compiles a seperate installer script.  The installer script will have all the files embedded into it, and can simply be executed, and it will walk the user through the installation.

* Determine was OS is in place
* ensure the required installation tools are available (tar, etc)
* install the required packages (nginx, fcgiwrap, etc...)
* ask the user where they want the site to be installed (provide a default)
* copy the html files
* copy the api's, set permissions
* create the database
* create the custom scripts directory
* setup the configfile
* setup TLS with certificates




## Packages

If possible will package up the service into the various package formats (pkg, rpm, deb,  ...)
But it will still require some sort of interactive installation.

## Container

This kind of service would be an ideal candidate to run in a container as it is highly isolated.