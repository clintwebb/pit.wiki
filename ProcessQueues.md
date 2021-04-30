# Process Queues

Since there are cases where the person providing or accessing information doesn't actually have the keys required to decompose the data they need, someone with higher access will be required to do that processing.
When this happens, the information ends up going on a Process Queue.

Queues are isolated to organisations.  There is no mechanism to queue a message between organisations (other than access to organisations).
All information in queues are in a Pack.
Every Pack in a queue is encrypted (with the public cert of the recipient of the pack).
Recipient of an entry in the queue will either be an Individual, or an Access Level.  (may also potentially be a Group, but not sure yet).

This will generally be used for only a small limited number of use cases.  Such as:
* Automated systems providing encrypted data that can only be unpacked by someone with the appropriate keys.
* Invitations/Authorisations


