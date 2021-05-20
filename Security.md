# Security

Since the overall purpose of this product is to securely store and maintain sensitive information, security is very important.   So how do we achieve security?

## The Server

> The back-end server that provides the service is where all the data is stored... so how is it secure?

All the secure information on the server is encrypted, and the back-end server has no access at all to the contents of that encrypted data.  Everything is encrypted at the Browser before sending anything to the server.  The backend server does not have the ability to decrypt the contents.

## The Browser

> Since everything is encrypted in the browser, how is my account secure?

When an account is created, a private/public keypair is generated for that user.  It is then protected by a hash of the username and password that the user chose.  The encrypted copy of the password is saved in the browser storage, and sent to the server so that the user can retrieve it when they use a different device.


## Vulnerabilities

The vulnerabilities listed here are not specific to this service, but to everything in general.

* Short passwords
* 

* 