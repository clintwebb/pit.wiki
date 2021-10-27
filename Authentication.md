# Authentication

Since all the decoding of the sensitive information will be at the users endpoint (their browser), we need to ensure that the authentication process is secure.  Also it needs to be able to withstand brute force attacks even if the raw server data is obtained.

> NOTE that although the system uses encryption and stores very little un-encrypted data on the server, the experience for the user, should be as close as possible to what they are used to with a regular older system.

## First Login

PIT is generally intended that anyone who has access to the server, can create accounts on it, and use it (although that can be locked down when implemented).
When the user accesses the site, they are presented with a login page, and if open to all users, an option to create an account.

### Creating an account on an open system.

* User accesses the website.
* User selects that they want to create an account.
* User enters in the required details (username, password)
    * The username and password entered by the user, will be used to generate a large hashed string (long-passphrase).
    * A private/public key pair for the user is generated in the browser.
    * A copy of the private key will be protected by that large string (passphrase).
    * Browser generates some semi random data (which we will call an Account-Guard)
    * Browser sends an account creation request, which includes:
        * A copy of the Account-Guard data that has been hashed with the long-passphrase
        * A copy of the raw Account-Guard data.
        * A copy of the users-private key that has been protected by the long-passphrase
        * Clients public key (for further signature validation).
    * Server receives this packet, creates an account with the very very basics.  Nothing else is known about it, other than it is a unique account.  The server doesn't know the username or the password.
    * This means that the server has an ecnrypted copy of the private-key for the account, but does not have a copy of the passphrase that was used to encrypt it.  So it cannot use it.  It is only storing it so that authentication can be done on browsers that do not have a copy of the key (ie, the user uses a different browser to access the service.  They need to use their username and password correctly to obtain a copy of the private-key and to decrypt it)
    * All the relevant information is stored in the browser localStorage.   However, the actual information is protected by the long-password.  When the user opens the browser, it will not be able to access the information, so will ask for the username and password.  That will be used to decrypt the data stored locally, and will put that in the sessionStorage (which will disappear when the browser session is closed).
* Since the account is new, a default Organisation will be created in the browser, encrypted and sent to the server.  This will be the basis of all future changes and additions to the users stored information.
* Since this organisation is tied to the User account (the only thing actually), then the server will need to make note of it.
* Browser will then walk the user through setting up any additional information.  They will be warned that unless they specifically request it, others wont have access to any of their details.
* Account details are saved on the server.



### Creating an account on a closed system.

Closed systems can be implemented in several ways (but these will only be implemented when there is a demand for it).
* Login via LDAP
* New Account by invitation
* New Account restricted to email authentication over specific limited domains
* Login by approval



### Logging in on same browser

* When the user accesses the site, it looks in the localStorage and sessionStorage data to verify it has all the information it needs.
* If the user did not specify to remember the login details, it will ask the user for username and password.
    * Browser will validate the username and password against the stored data to validate.
    * Using the stored credentials, Browser will request from the server to validate the account.
    * Once validated, browser will request the orgpack for the user.
    * when it has the orgpack, it will obtain the list of other orgs that the user has access to.   It will then request those Orgs as well.
    * Browser will frequently request primary queue updates (which are notifications, requests for approval, acknowledgements of approval, warnings, etc)
    * Browser will process the primary queue updates, and alert the user of items that need to be actioned.  (note that entries in the primary queue will potentially cancel out.  there might be a message that says "please approve this" and then another message in the queue where you approved it.  This no longer requires action.

### Logging in on a new system (that doesn't have stored data)

Although most people will use the same computer to access the site, that wont always be the case.  If they try to login on a different computer, we want the experience to be the same as they are already currently used to (we dont want to make them carry around a certificate wallet, or anything else they aren't used to).  They just want to type in their username and password and access the services like they already have been doing.  But we need to do it in a way that keeps all the data secure.  In theory, we could do this every time, and not actually store anything on their computer.

* User will access the website.
  * Browser will detect it has no stored information.
  * Browser will ask the User for username and password.
* User will enter in the Username and Password for the account.
  * Browser will request initial verification of account, providing:
    * hashed userid
  * Server will return the Account-Guard string.
  * Browser will then generate the Account-Guard-Hash
  * Browser will send the Account-Guard-Hash to the Server, providing:
    * hashed userid
    * Account-Guard-Hash
  * Server will verify that the Account-Guard-Hash matches the stored value.  If they match, will return:
    * the encrypted private-key for the User.
    * the org-pack for that user.
  * Browser will use the Username and Password to decrypt the private-key
  * Browser will use the private-key to extract the pack-key for the OrgPack.
  * Browser will use the pack-key to decrypt the OrgPack.
  * Browser will process the OrgPack and update the dashboard display with the relevant information.
* User can use the service.

### Logging in on a public system (don't store data)

This will be similar to logging in on a new system, except that it will not store the information in the browser storage, but will instead be in session storage.  It will also inform the server to put a very small timeout on the session-key.   This means that the actual browser will need to periodically tell the server to update the session key, but it will only do that while the user is interacting with the site (even if it is all local in the browser and not needing to commit information to the site data.  



## What happens after login is successful?

The browser must build up all the relevant data.   Assuming that 

