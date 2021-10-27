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

## Implementation

This would be a little tricky to implement, as we need to balance the ability to perform the functionality, and the security and integrity of the data.

If an Organisation has flagged for the Public-key to be exposed, any entity can hit the PIT service and ask for the public-key.  It can then package up some information, encrypt it with the public key, and submit it to the Process Queue.

When users who have access to the Organisation login, behind-the-scenes it will begin processing items off the Process Queue.   Depending on how the organisation is configured, some items can be added automatically to the Organisation.  Some things, such as Access Requests, would require an actual authorisation (a member specifically accepts the request).

When a ProcessQueue pack is sent to the client, it is not necessarily moved from the Queue, but is marked to indicate that a user has began to process it.  It does this by marking the UserID of the user that initiated it.  When the browser does process it, it will send a message to the server, telling it to remove that entry from the queue.  We mark the item with the userID, so that other sessions occurring at the same time don't also start processing it and doubling the info.   However, every time a session checks the queue, it will reset any items that have been sitting beyond the time-limit.  This will most likely because the browser was closed before it could process the request.

The part here that might need tuning is organisation access requests.  For these ones, we want them to be sent out to all the members of the organisation that are online.
