# Overview

PIT will provide general PKI infrastructure functionality in a web interface for general system operators, as well as store sensitive data (like private keys and other security information), in a secure way.

It is not intended to be a fully integrated enterprise PKI system, but instead a simple and easy to use (and scale) system to store sensitive security information.


# Design Goals

* Secured data can be stored on unsecured locations (ie, public cloud).
* Generally all the actual secure functionality will be done locally in browser, and encrypted data will be stored on the server.  The server itself will have no way to decrypt the data.
* Simple to install and setup.

# Operational Functionality

* Store, View and Retrieve certificates and private keys.
* Generate new Private-Keys and CSR's (either manually or through a template)
* Setup and maintain user access
* Make note of certificate expiry
* Maintain a self-signed Certificate Signing Authority  for internal certificates.
* Store passwords and other secured information, as well as files (doesn't just have to be certificates).
* document the required operations to complete installation of the certificate (wiki-like).

It (potentially) may provide:
* Rosters of admins to be assigned certificates to manage.
* Scripts integration to be performed by authorised users, or automatically.  This may be difficult, but would basically mean that a packet of data and the appropriate script will be created by an authorized user (at the click of a button), and delivered to a system that has the means to execute it.  Generally this might be a system that automatically is able to update certificates within company systems.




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
* [Logging](Logging)

# Browser Performance

Since most of the heavy work will actually be done at the Browser, this means that everything needs to be designed so that it can be done linearly and with high performance, while also showing that even if inappropriate data is available to the browser, it is unable to decrypt and process it.

So that the browser doesn't have to decrypt and decipher the entire chain each time, it will certainly be able to encapsulate the general structure and store it in the site or session data within the browser.  The browser would create this 'snapshot' of the organisational structure.  The structure snapshot wont contain all the details, but will essentially allow the browser to display the folder structure rather quickly. When the user wants to open a specific item, then they can do so rather quickly also.

## Compression

Since we will generally be storing chunks of data, it would be a benefit if we can reduce the size of such data.  Since almost all the actual processing is being done in browsers, and therefore JavaScript, if we are going to compress the data, then that is where we would be doing it (and remember, potentially doing it on Mobile Phones).

There exists a very interesting javascript compression library.  See [lz-string](https://pieroxy.net/blog/pages/lz-string/index.html)

> This compression will be applied to items that will ONLY be processed in the browser.   Anything that needs to be processed server-side (such as public keys, etc) will not be compressed, because the server-side will not have easy access to the same decompression algorithm.


# Revoking User Access

Since everything is stored in a highly encrypted linear fashion, unfortunately this does become a problem when revoking access.   Because prior to that revocation, the user had access to the information, now we need to ensure that they dont.  First we should assume that the user might have stored that information somewhere else, so it is no longer secure and should be changed.  The system should therefore flag every item that the user potentially had access to, and the administrators should make steps to change the relevant items.

But the primary thing, is to replace all the current data, with new ones that have been encoded with a new key (because the revoked user could still have a copy of the old key).

But to reduce the effort, we can give them the opportunity to either recode everything from that level and below, or just the Groups that the particular user accessed.  If there is a possibility that the user might have gained access to the raw data on the PIT server, then should recode it all... but if that is unlikely then it will be more efficient just to re-code the groups that the user accessed.


Additional things to design and document:
* Backup strategy.
* Recovery strategy.

