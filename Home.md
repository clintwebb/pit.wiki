Welcome to the pit wiki!

# Overview

Will provide general PKI infrastructure functionality in a web interface for general system operators.
It is not intended to be a fully integrated enterprise PKI system, but instead a simple and easy to use (and scale) system to store sensite security information.

It will provide:
* the ability to template certificate requirements, so that they can be renewed easily every year.
* Rosters of admins to be assigned certificates to manage.
* generate a new Private-Key and CSR based on the template, and securely stored in the system.
* attached signed certificates for later access and use.
* document the required operations to complete installation of the certificate (wiki-like).
* also provide the ability to store passwords, and files.

# Design Goals

* Secured data can be stored on unsecured locations (ie, public cloud).
* Generally all the actual secure functionality will be done locally in browser, and encrypted data will be stored on the server.  The server itself will have no way to decrypt the data.
* Simple to install and setup.

# Operational Functionality

* View / Retrieve stored certificates and private keys.
* Generate new Private-Keys and CSR's
* Store Private Keys
* Store Signed Certificates
* Create a template for a Key/CSR that will be generated periodically (basically just store the CSR content so another can be created at the push of a button).
* Setup user access
* Make note of certificate expiry
* Setup roster of applicable users to manage certificates due to expire.
* Maintain a self-signed certificate repository for internal certificates.
* Store passwords and other secured information, as well as files.




Technical Implementation

* Various Javscript libraries and projects provide the the ability o generate keys, generate CSR's, decode certificate details... etc.
* Backend data could be stored in a simple sqlite database file.  However, most of the data (all of the secure data) would simply just be stored as textual blobs of encrypted and encoded data.  Anyone obtaining the database file will still not have access to the secured content (because it was encrypted by the user before even arriving at the server).
* The backend server itself does very little PKI stuff.  All it does is maintain user details, and blobs of encrypted data..    all the actual functionality will be done in the browser, where it requests these blobs of data and decodes it locally with passphrases from the user that have not been sent to the server.
* When initially being setup, one administrator user is created.  It establishes its own PKI and credentials that will be used to encrypt all the stored data.  In order for another user to be creatred, their details are setup, they must create all their secure login information, and once completed, request access to the secured zone (and providing its public cert).  An existing administrator, must then approve access, where they are then provided an encrypted key that is used to decrypt the zone data.
* Every time new data is entered, a new key is used to encode it.  That key is stored in a list, but encrypted with the master key.   In order to decode a blob, you must obtain the blob-key, then use the master key to decode that blob-key, and then use the blob-key to decode the blob.
* This also means that some information can also be protected at higher levels.  For example, a normal admin may be able to do certain operations, but in order to obtain existing private keys, they may first require another admin to approve their request.  To do this, they request access, an email will be sent to the admin, the admin logs in and approves the request.  While approviing it, it will obtain the blob, decode it, and re-encode it with a new random key, the random-key is then encrypted with the users public cert.  The approval, random key (encrypted) and the blob of data (encrypted) is then stored in a queue for that user (and an email sent).  It will only remain in the queue for a certain time before it expired.  When the user logs in and accesses it, they will be able to use their private key to decode it all.
* The service will also have the ability to store files.  Since these could be of arbitrary sized, and will generally be isolated, they will be stored differently.  They will also be encrypted, but will not be stored in the database, but instead as seperate files.



Additional things to design and document:
* Backup strategy.
* Recovery strategy.

