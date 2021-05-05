# Organisation Targets

This is setup by the organisation (none exist by default), to allow external parties to submit data to the organisation.

Each target will have a seperate private-public key pair established, unique to that target.
A specific Group in the organisation will be specified to receive these entries.
It can be configured to automatically be accepted, or must be reviewed.

When an entry is submitted, it first is verified that it is a valid target, and if so, it will then be put on the [ProcessQueue](ProcessQueue) for that organisation.

> What is this for?

The most common case, is where you have some automated system, that sets some unique value which needs to be stored somewhere.
For example, you have automated processes that build up systems.  As part of that process, it sets up accounts and gives them unique passwords.   It can then send those unqiue passwords to be stored in this organisation.  For it to do that, it doesn't need to be a member of the organisation, it just sumbits the data, and then an actual member facilitates its inclusion into the organisation.