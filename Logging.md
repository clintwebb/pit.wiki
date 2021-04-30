# Logging

Since every action done on the Data in an Organisation is actually controlled by the end-user, we may also want to have some back-end logging of the packets that each client is requesting.  We could in theory do this via normal logging of the HTTP service.   

Since the packs are already encrypted, we could just make them publically available and rely on the strength of the encryption.

However, that may be a little brazen.   Yes, the file names would be hard to guess.  We only want to provide files to an end-point that is at least authorized to access teh pack (even if they dont have the key level access to open the pack).

So to add this level of data security, all requests for packs will be done through the [API](API).

Whenever a user requests a pack, it will be logged into the system.

## How?

When a user logs into the system (in whatever way) they establish a session.  The session only has a limited life-time, and when it expires, a new session is established.  These sessions will be logged.

When a user is accepted into an Organisation, that information will be marked against that users account (mostly because the authorisation process kind of requires it).   

Packs are stored so that the system itself knows which Organisation the pack belongs to.  It doesn't know if the user has access to the pack, but will know that the user has access to the organisation.

A pack will only be provided to those who have a session established, and have completed the authorisation process for the organisation.

When a new account is created, and an organisation already pre-established for that account, that is all marked off.  So the user will have authority to request the packs that belong to that users personal organisation.