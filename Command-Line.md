The command line utility ```a2md``` (name preliminary), offers usage information when you start it:

```
usage: a2md [options] cmd [cmd options] [args]
	Show and manipulate Apache Manged Domains
  with the following options:
  -a | --acme    arg	the url of the ACME server directory
  -d | --dir    arg	directory for file data
  -h | --help    	print usage information
  -j | --json    	produce json output
  -q | --quiet    	produce less output
  -t | --terms    arg	you agree to the terms of services (url)
  -v | --verbose    	produce more output
  -V | --version    	print version
  using one of the following commands:
  	acme cmd [opts] [args]
  		play with the ACME server
  	add [opts] domain [domain...]
  		Adds a new mananged domain. Must not overlap with existing domains.
  	update name [ 'aspect' args ]
  		update a managed domain's properties, where 'aspect' 
  		is one of: 'domains', 'ca', 'account', 'contacts' or 'agreement'
  	drive [md...]
  		drive all or the mentioned managed domains toward completeness
  	list
  		list all managed domains
  	store cmd [opts] [args]
  		manipulate the MD store
```
Some of these options are more useful in testing. We leave them in for your curiosity, but please make a backup copy of your files before you experiment with them.

The most useful one to a server administrator are probably ```list``` to see the current status of all managed domains and ```drive``` with which you can signup/renew certificates from outside the server.

For example, if you have a cluster setup, ```auto``` drive mode is not for you, as each cluster node would try to get its own certificate. Probably better to use ```a2md``` and copy the files regularly to other nodes.
