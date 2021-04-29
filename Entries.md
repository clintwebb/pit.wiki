# Entries

Entries (or Entry) is a singular item that might comprise of multiple parts.  For most cases, we are talking about Certificates, so an Entry might have a Public Certificate, CA Chain, Private Key, CSR template, Implementation Instructions, Implementation Scripts, Triggers, other Data.

It can even contain historical information.  This means it might have multiple versions of a certificate and key.

Since it can contain a combination of these things (and potentially others), it will be loosely referred to as a single item, but things inside it, can also be uniquely identified also.


Note that when storing a certificate, the user will generally "upload" a PEM or p12 file, which may or may not contain the CA Chain.   But when the system examines it, it can look at the signing identifiers, and look within the organisation (this the user has access to), to find the CA Chain.  Internally it will then indicate that there is a link between the certificate and the signing certs.  This means that users will be able to look at a CA, and see what certs in the system were signed by it.  Useful especially when the CA is being deprecated.


## Elevated Rights.

In some situations, a group of data might be limited to an Access Level, but the information can be granted by approval from someone with the right access level.
An example might be root passwords.  If we have a system where root passwords are randomised but stored in the system, but we only want to do that with manager approval, then the Admin might select it, and ask for Approval.  The Manager (or whatever level is configured) will then need to Approve this request.  Behind the scenes when this is done, the Manager account will take the sensitive data, and encrypt it with a temporary key.  It will then store that data in a time-limited queue (meaning it will be purged after a certain time).  The key used to encrypt it is then encrypted with the Public cert of the user that asked for access.  The encrypted key is then placed in the Process Queue.  If configured, the Manager would have gotten an email (or some other message) letting them know the user wanted access.  When they actioned the approval, the user would have then received an email (or some other message) letting them know that the approval was granted.  The user then has to login and obtain the encrypted data (from their incoming notifications, or by going to entry she was looking at)





