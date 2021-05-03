# Authentication

Since all the decoding of the sensitive information will be at the users endpoint (their browser), we need to ensure that the authentication process is secure.  Also it needs to be able to withstand brute force attacks even if the raw server data is obtained.

NOTE that although the system uses encryption and stores very little un-encrypted data on the server, the experience for the user, should be as close as possible to what they are used to with a regular older system.

## First Login

PIT is generally intended that anyone who has access to the server, can create accounts on it, and use it (although that can be locked down when implemented).
When the user accesses the site, they are presented with a login page, and if open to all users, an option to create an account.

### Creating an account on an open system.

* User accesses the website.
* User selects that they want to create an account.
* User enters in the required details (username, password)
    * Secondary secure [session](Sessions) is established (this is done with every data interaction)
        * Browser generates a private/public key pair for the session.
        * Browser sends a request to the server to establish a session, and provides the public key.
        * The server generates a unique private/public pair for the user session.
        * The server determines a hash of the server-key and the client-key to generate a sessionID.
        * The server sends the sessionID, and the public key to the user, encrypted by the client-session-key (all sensitive data after this point will be encrypted by the client browser before sending to the server, and by the server before sending to the client).
    * The username and password entered by the user, will be used to generate a large string (hashed).
    * A private/public key pair for the user is generated in the browser.
    * A copy of the private key will be protected by that large string (passphrase).
    * Browser generates some semi random data (which we will call an Account-Guard)
    * Browser sends an account creation request, which includes:
        * A copy of the Account-Guard data that has been hashed with the long-passphrase
        * A copy of the raw Account-Guard data.
        * A copy of the users-private key that has been protected by the long-passphrase
    * Server receives this packet, creates an account with the very very basics.  Nothing else is known about it, other than it is a unique account.  The server doesn't know the username or the password.  It doesn't even have the public key.
    * This means that the server has a copy of the private-key for the account.  But does not have a copy of the passphrase that was used to encrypt it.  So it cannot use it.  It is only storing it so that authentication can be done one browsers that do not have a copy of the key (ie, the user uses a different browser to access the service.  They need to use their username and password correctly to obtain a copy of the private-key and to decrypt it)
    * All the relevant information is stored in the browser storage.
* Since the account is new, a default Group pack will be created in the browser, encrypted and sent to the server.  This will be the basis of all future changes and additions to the users stored information.
* Browser will then walk the user through setting up any additional information.  They will be warned that unless they specifically request it, others wont have access to any of their details.
* Account details are saved on the server.



### Creating an account on a closed system.

Closed systems can be implemented in several ways (but these will only be implemented when there is a demand for it).
* Login via LDAP
* New Account by invitation
* New Account restricted to email authentication over specific limited domains
* Login by approval



### Logging in on same browser

* When the user accesses the site, it looks in the session data to verify it has all the information it needs.
* If the session has not expired, it will attempt to return to the information that was being presented (for example, if a browser is closed)
* If the session has expired, it will ask the user for username and password.
    * Browser will validate the username and password against the stored data to validate.
    * Using the stored credentials, Browser will request from the server to validate the account.
    * Browser will know what the last session version number was, it will ask for updates from the primary queue.
    * Server will send the primary queue updates (which are notifications, requests for approval, acknowledgements of approval, warnings, etc)
    * Browser will process the primary queue updates, and alert the user of items that need to be actioned.  (note that entries in the primary queue will potentially cancel out.  there might be a message that says "please approve this" and then another message in the queue where you approved it.  This no longer requires action.

### Logging in on a new system (that doesn't have stored data)

Although most people will use the same computer to access the site, that wont always be the case.  If they try to login on a different computer, we want the experience to be the same as they are already currently used to (we dont want to make them carry around a certificate wallet, or anything else they aren't used to).  They just want to type in their username and password and access the services like they already have been doing.  But we need to do it in a way that keeps all the data secure.  In theory, we could do this every time, and not actually store anything on their computer.

* User will access the website.
* Browser will detect it has no stored information.
* Browser will initiate a [session](Sessions).
* Browser will ask the user for username and password.
* Browser will request initial verification of account (username presented, password hashed).
* Server will send encrypted key packet, if hash is accepted.
* Browser will extract from the key packet, the users private key block.
* Browser will hash the username and password to establish the passphrase to unlock the private key.
* Browser will now request the appropriate Group packs.
* Browser will apply the required information to the browser storage to use again in the future.

### Logging in on a public system (don't store data)

This will be similar to logging in on a new system, except that it will not store the information in the browser storage, but will instead be in session storage.  It will also inform the server to put a very small timeout on the session-key.   This means that the actual browser will need to periodically tell the server to update the session key, but it will only do that while the user is interacting with the site (even if it is all local in the browser and not needing to commit information to the site data.  


