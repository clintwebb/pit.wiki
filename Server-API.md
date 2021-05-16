# Server API

The communications to the server will actually occur in two layers... the Session Layer and the Data Layer

## Session Layer

The Server API will actually be quite simple on the very outer layer, it will only be to establish a [session](Sessions), send data through the session, or close the session.

There will also be a simple section to allow for direct submissions of data to a ProcessQueue.

### Create a session

`api/1/session`

This will expect:
* Client-session-public-key

The server will respond with a JSON pack encrypted with the client-public-key containing:
* Status
* SessionID
* Server-session-public-key
* expire-time

But note that it is encrypted, so what it actually will send, is a JSON pack with:
* pack-key (this is encrypted with the client-public-key)
* pack-data (this is encrypted with the pack-key)

## New Account

`api/1/newaccount`

This is where the client is requesting the creation of a new account.

Client will send:
* guard-hash - A copy of the Account-Guard data that has been hashed with the long-passphrase
* guard-raw - A copy of the raw Account-Guard data.
* copy - A copy of the users-private key that has been protected by the long-passphrase
* root - Pack containing the root account details for this account.
* public - public key for this account.  This will be used to validate the signatures of packs relating to this user.

Server will respond with:
* status - true if the account was created
* 


## Session Data

`api/1/data`

This is where the client is sending a request to the server.  But it is encrypted at the session level.

Client will send:
* SessionID
* pack-key (encrypted with server-session-public-key)
* pack-data (encrypted with pack-key)
* pack-signature (signed with client-session-private-key)

Server will respond with a response packet (which will vary depending on what requests were actually in the encrypted pack)
But at the session level, server will respond with:
* pack-key (encrypted with client-session-public-key)
* pack-data (encrypted with pack-key)
* pack-signature (signed with server-session-private-key)

> Question: Should the pack-signature be of the encrypted pack-data?  or the contents of it before it was encrypted?


## Closing Session

Closing of the session is actually within the encrypted data pack itself, there is no outside-layer interface to close the session. This is  method to ensure that it is a legitimate request and that the one requesting, actually has the private-key for the session.

## Submit

`api/1/submit`

These are for special cases where a session isn't practical (one-time submissions of information).
These will only apply to a specific organisation
It will contain:
* OrgTarget (a unique value specified by an organisation as a suitable target for these submissions)
* pack-key (encrypted with orgtarget-public-key)
* pack-data (encrypted with the pack-key)

Response will be a generic OK/FAIL.



## Data Layer

Within each session data pack, data formatted the same way as if it had been sent through normal HTTP Form methods.  Key value pairs.

Each data pack is ess
