# Entries

Entries (or Entry) is a singular item that might comprise of multiple parts.  For most cases, we are talking about Certificates, so an Entry might have a Public Certificate, CA Chain, Private Key, CSR template, Implementation Instructions, Implementation Scripts, Triggers, other Data.

Since entries can be [chained](PacketChains), It can even contain historical information .  This means it might have multiple versions of a certificate and key.

Since it can contain a combination of these things (and potentially others), it will be loosely referred to as a single item, but things inside it, can also be uniquely identified also.

Note that when storing a certificate, the user will generally "upload" a PEM or p12 file, which may or may not contain the CA Chain.   But when the system examines it, it can look at the signing identifiers, and look within the organisation (this the user has access to), to find the CA Chain.  Internally it will then indicate that there is a link between the certificate and the signing certs.  This means that users will be able to look at a CA, and see what certs in the system were signed by it.  Useful especially when the CA is being deprecated.


