# Sessions

## Adjustment

> The idea of having a seperate session communications layer was preferred to counter for simple man-in-the-middle attacks... however, while attempting to implement it, it has revealled that it adds a significant amount of user-impacting complication.  I will now look at the possibility of implementing everything without the need for a session.

> All the actual datapacks are already encrypted at the browser level... so we can just store them.  

> When creating a new account, the client sends the Public key, and requests an account be created.  



The service is provided as a web-service, but may not be able to ensure a secure connection, so an added layer of security is included.  This ensures that even if over an insecure connection, the datapacks themselves are double encrypted, once at the session layer, and once at the pack layer.

Whenever the clients browser is about to deal with secure data, it asks the Server to establish a Session.

Note that an active session does not mean that the client has been authenticated.  All authentication happens over an established session.  Having a session does not provide any elevated access.  It only adds an additional layer of security.

That being said... if we do end up supporting SSO or any other secondary authenticated system, then we probably will use the Sessions layer to maintain that authentication.  However, that will not be developed until there is a need or desire for such functionality.

On the Server, session details are stored in the [Database](DatabaseStructure).

On the Client browser, the session details are stored in the [window.sessionStorage](https://www.w3schools.com/html/html5_webstorage.asp) in the browser.  It only exists while the browser tab is open.  Yes, that does mean that if you have multiple tabs open for this service, each will have its own session.

## Establishing a new session

* Client:
    * generates a random private key, and stores in the Browser Session data.  (Client-private-key)
    * extracts the public key from the private key.  (Client-public-key)
    * sends a request to the server to initiate a new session, providing:
        * the Client-public-key.
* Server:
    * receives the request.
    * generates a random private key (Server-private-key)
    * extracts the public key from the private key.  (Server-public-key)
    * generates a SessionID (random or sequential... tbd)
    * Inserts an entry into the Sessions database table, which will have
        * SessionID
        * ExpireTime
    * Server saves the client cert file.
    * Server generates a response packet, which includes
        * Status (success, fail)
        * SessionID
        * Server-public-key
        * ExpireRenewal (actual session expiry timeout)
    * Server encrypts the response-packet with the Client-public-key, creating a JSON encoded Pack (including the encrypted key, and data)
    * Server responds to the initial query with the response-packet.

Note that the the only keys that are transferred between parties are the Public keys.  The private keys always only remain on their respective sides of the connection.

## Using the session

Every time the browser interacts with the server regarding 'Data', it will require a session.  It will store that data in the Browsers session data.

* Client checks for existing session info.
* Check that the time of the session has not expired.
    * If it has expired, then initiate the process of requesting a new session.
* Use the server-public-key to encrypt the pack of data.
* Send request to the server, which includes the sessionID, and the encrypted packet block.
* The server processes the request and responds.
    * If the response was that the session had expired, then initiate a new session, re-encrypt the data block and send again.
* Use the client-private-key to decrypt the Key included in the response.
* use the decrypted key, to decrypt the data-block (which should be JSON).
* Update the session info with a new expiry time which is current-time + the session renewal time.

## Closing a session

When a client actually logs out of the site in the browser, then a request is made to cancel the client session.  Note however, that the request to cancel, is actually inside the encrypted packet being sent.  You cannot cancel the session without knowing the client-private-key.  

On the server, to cancel a session, it simply removes the entry from the database.

## Sessions timing out.

Since in many cases, people will simply close the tab in their browser, or leave it idle for a time, so there will be no specific action which forces a timeout.

Whenever a session is utilised (ie, the clients sends some data inside a session-packet), the expiry time for that session in the database is adjusted (basically current-time plus the renewal time).  At the same time, it will also purge any entries that have expired.

## Invalid Sessions

When a request is made to the server, it is encrypted by the browser with the session details it has.  However, if the session is no longer valid (which can be for many reasons), then a new session will need to be established and the old session discarded.

> Why can sessions be invalid?

When a Session exists, it is given an Expiry time, and an Expiry Renewal Value.  The server keeps track of the sessions, but it is based on its time.   The client also keeps track of the expiry, but in its own time.   A specific renewal value is determined during the intiation of the session, and that is used to adjust the expiry time on both sides.. however, it is possible for the server and client to be out of sync with time.  Also, if the client or server changes time due to day-light-savings time, then its possible for the sessions to then become invalid.

## Renewal Times

When the client attempts to establish a connection, the server tells it the session timeout.  Whenever the browser needs to comminicate to the server, it will use that session as long as the time hasn't expired.  Every time it does talk to the server, it will reset the time on the session.


## Maintaining a Session

While the user is actively using the Browser application (ie, mouse movement inside the window, clicking on things, etc), the browser will send a message periodically (roughly every minute) to the server, just to keep the session open.  This will not normally be needed just for the session, but also to handle incoming [ProcessQueue](ProcessQueue) packs.  Essentially the browser is saying "Do you have anything new for me?".  This also refreshes the session.

If the user is not actively using the Browser tab, as long as the browser hasn't paused it, it will send a request to the server less frequently, but still periodically... maybe every 5 minutes.  However, note that browsers will pause activity in tabs that are not being used by the user.  This is out of our control, and still works for us anyway.   

If the session does timeout, the only affect for the user is that it might take a little longer than normal to do what they are expecting it to do.


## Other...

> What doesn't use a session?

Accessing static resources from the site does not require a session.  Images, Javascript, css, html... etc.  
However, when performing operations (or accessing data), the browser will first setup a session.  

Also, there is a use-case where external parties can send data to an organisation without actually being a part of the organisation.  Since these interactions are typically a one-way state-less interaction, there is not much point in spending resources on establishing a session.
