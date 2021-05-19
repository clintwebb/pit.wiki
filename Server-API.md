# Server API

## New Account

`/api/1/newaccount`

This is where the client is requesting the creation of a new account.

Client will send:
* id-hash - a hashed copy of the users login.
* guard-hash - A copy of the Account-Guard data that has been hashed with the long-passphrase
* guard-raw - A copy of the raw Account-Guard data.
* copy - A copy of the users-private key that has been protected by the long-passphrase
* root - Pack containing the root account details for this account (root-hash will be saved in the database).
  * root-hash
  * root-key
  * root-data
  * root-sign
* public - public key for this account.  This will be used to validate the signatures of packs relating to this user.

On Success:
* success:true

On Failure:
* success:false  
* reason: 
  * exists - userid hash already exists.
  * invalid - root pack was invalid.

## Login

`/api/1/login`

This will be used when the browser doesn't have the information stored locally.
Note that the login process is a two-step process.  First the browser provides the id-hash, and the server responds with the guard-raw.  The next step is 

### First step:

Client will send:
* id-hash

Server will respond with:
* guard-raw

### Second Step:

Client will send:
* id-hash
* guard-hash

Server will validate that the guard-hash matches and respond with:
* copy - the copy of the user private key.

## New Organisations

`/api/1/neworg`

Client Sends:
* id-hash - of the user creating the org.
* org-public - public key of the organisation
* 

## List Organisations

`/api/1/listorgs`

List the organisations that a user has access to.  This does not actually give access to the data, as that needs to be in the encrypted packs.

Client sends:
* id-hash

Server sends:
* org-list - array of org-hash's for that user 

## Update Org Root

The root pack of every organisation is the hinging point.  Once a pack has been stored, it cannot be changed, so everything chains together.  New packs point to the next pack that used to be the root pack.  So when something is changed in an organisation, then the root pack for the organisation is updated.


## Data Packet

When a user is updating information, the browser will generate a new structure, and then submit it.  However, in order to do so, 


## Submit

`api/1/submit`

These are for special cases where a session isn't practical (one-time submissions of information).
This is different to submitting data permanently to an organisation, as in those cases a private key is required.
In this case, only a public key is required, but the information will be put on a queue, and someone with a private key will process it.

These will only apply to a specific organisation
It will contain:
* OrgTarget (a unique value specified by an organisation as a suitable target for these submissions)
* pack-key (encrypted with orgtarget-public-key)
* pack-data (encrypted with the pack-key)

Response will be a generic OK/FAIL.

## Check Queues

`/api/1/checkqueue`

When a user logs in, in the background, the browser will being processing messages that are in the queues for the organisations.   These messages will be processed automatically, or will sometimes require the user to perform an action.

The server will respond with some messages to process, but will only return 10 at a time.  If there are more than 10 messages, the browser will need to continue to check the queue.

The server will return:
* total - total number of messages to process
* list[10] - an array of messages to process (limited to 10)



