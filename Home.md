# Overview

PIT will provide general PKI infrastructure functionality in a web interface for general system operators, as well as store sensitive data (like private keys and other security information), in a secure way.

It is not intended to be a fully integrated enterprise PKI system, but instead a simple and easy to use (and scale) system to store sensitive security information.

It will provide:
* the ability to template certificate requirements, so that they can be renewed easily every year.
* generate a new Private-Key and CSR based on the template, and securely stored in the system.
* attached signed certificates for later access and use.
* document the required operations to complete installation of the certificate (wiki-like).
* also provide the ability to store passwords, and files.

It (potentially) may provide:
* Rosters of admins to be assigned certificates to manage.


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




# Technical Implementation

* [Authentication](Authentication)
* [Organisations](Organisations)
* [Process Queues](ProcessQueues)
* [Data Packs](Packs)
* [Favourites](Favourites)
* [Public](Public)
* [CSR Templates](Templates)
* [Backend Storage](BackendStorage)
* [Reminders](Reminders)

* Various Javscript libraries and projects provide the the ability to generate keys, generate CSR's, decode certificate details... etc.
* Backend data could be stored in a simple sqlite database file.  However, most of the data (all of the secure data) would simply just be stored as textual blobs of encrypted and encoded data.  Anyone obtaining the database file will still not have access to the secured content (because it was encrypted by the user before even arriving at the server).
* The backend server itself does very little PKI stuff.  All it does is maintain user details, and blobs of encrypted data..    all the actual functionality will be done in the browser, where it requests these blobs of data and decodes it locally with passphrases from the user that have not been sent to the server.
* When initially being setup, one administrator user is created.  It establishes its own PKI and credentials that will be used to encrypt all the stored data.  In order for another user to be created, their details are setup, they must create all their secure login information, and once completed, request access to the secured zone (and providing its public cert).  An existing administrator, must then approve access, where they are then provided an encrypted key that is used to decrypt the zone data.
* Every time new data is entered, a new key is used to encode it.  That key is stored in a list, but encrypted with the master key.   In order to decode a blob, you must obtain the blob-key, then use the master key to decode that blob-key, and then use the blob-key to decode the blob.
* This also means that some information can also be protected at higher levels.  For example, a normal admin may be able to do certain operations, but in order to obtain existing private keys, they may first require another admin to approve their request.  To do this, they request access, an email will be sent to the admin, the admin logs in and approves the request.  While approviing it, it will obtain the blob, decode it, and re-encode it with a new random key, the random-key is then encrypted with the users public cert.  The approval, random key (encrypted) and the blob of data (encrypted) is then stored in a queue for that user (and an email sent).  It will only remain in the queue for a certain time before it expires.  When the user logs in and accesses it, they will be able to use their private key to decode it all.
* The service will also have the ability to store files.  Since these could be of arbitrary sizes, and will generally be isolated, they will be stored differently.  They will also be encrypted, but will not be stored in the database, but instead as separate files.



# Browser Performance

Since most of the heavy work will actually be done at the Browser, this means that everything needs to be designed so that it can be done linearly and with high performance, while also showing that even if inappropriate data is available to the browser, it is unable to decrypt and process it.

So that the browser doesn't have to decrypt and decipher the entire chain each time, it will certainly be able to encapsulate the general structure and store it in the site or session data within the browser.  The browser would create this 'snapshot' of the organisational structure.  The structure snapshot wont contain all the details, but will essentially allow the browser to display the folder structure rather quickly. When the user wants to open a specific item, then they can do so rather quickly also.

When the 'snapshot' is taken and stored in the browser, it will make note of the Pack that it last represented.  Then, when the user next logs in, it is told what the current head Pack is for the groups.  It can then load in each pack from the head, queuing them up for processing until it finds the one that it already knew about, then it processes each pack from the queue, updating the snapshot as it goes.

Note that the snapshot will not be entirely definitive.  Because each group within it, will essentially maintain its own snapshot, as each group essentially has its own pack-chain.

The most intensive part of the process is when a large re-structuring occurs (Access Layers are altered, or users are removed from the organisation).  In this case, all the keys need to be re-coded, and can take some time.   This could also be done in a partial way, and also when other users access the service.  While they are using it, in the background it can be rebuilding the structure.  Once all the items have been recoded, then the old keys would be retired.

## Compression

Since we will generally be storing chunks of data, it would be a benefit if we can reduce the size of such data.  Since almost all the actual processing is being done in browsers, and therefore JavaScript, if we are going to compress the data, then that is where we would be doing it (and remember, potentially doing it on Mobile Phones).

There exists a very interesting javascript compression library.  See [lz-string](https://pieroxy.net/blog/pages/lz-string/index.html)


# Revoking User Access

Since everything is stored in a highly encrypted linear fashion, unfortunately this does become a problem when revoking access.   Because prior to that revocation, the user had access to the information, now we need to ensure that they dont.  First we should assume that the user might have stored that information somewhere else, so it is no longer secure and should be changed.  The system should therefore flag every item that the user actually retrieved (yes the system will log when particular items are requested, those will now be tainted).

But the primary thing, is to replace all the current data, with new ones that have been encoded with a new key (because the revoked user could still have a copy of the old key).

But to reduce teh effort, we can give them the opportunity to either recode everything from that level and below, or just the Groups that the particular user accessed.  If there is a possibility that the user might have gained access to the raw data on the PIT server, then should recode it all... but if that is inlikely then it will be more efficient just to re-code the groups that the user accessed.

As an example, if we have the following Access Levels defined.

* (1)  Manager
* (10) Admin
* (20) Developers
* (30) Customers
* (90) Public

The higher up in the list, the more that needs to be recoded.   If someone with Level 30 (Customer) access is revoked, then we only need to recode the items that were encoded using the Level 30 and Level 90 keys in the specified groups (or all of them).







Additional things to design and document:
* Backup strategy.
* Recovery strategy.

