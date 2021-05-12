# Organisations

> NOTE: The term Organisation is just a way of grouping items that are isolated in some way.  We could also use the term Zones.

Organisations are just a mechanism to group information and make it available to authorised members of that organisation.
It could be of a team, of a project, or of an actual organisation... the real world group is irrelevant, but within the product, it represents an isolated structure.

Users can be members of different organisations, but organisations themselves do not have any interactions.
There is no information shared between organisations.  There is no hierarchy of organisations.

A user to the system can create an organisation.  However, the organisation isn't specifically tied to that user, other than that user created it, therefore they would start out having access to it, and can invite/allow others to access that organisation.   The person who created the Organisation can also be removed from it.  Everyone who has access to the organisation, actually has full control of it.

On a side note, each users Personal structure that was setup when they created the account, is, in itself, an organisation.  Behaves the same way, but is created automatically for the user.  In order for someone to access another organisation, it needs to be linked to the users primary organisation (meaning they now have access, and that access is stored in the users primary organisation).

Note that anyone given access to an organisation, will have full control of that organisation.  They have the technical means to make any changes.


## Encryption of Data

### Public and Private Keys.

There is a Private/Public key-pair, and that is used to encrypt and decrypt the packing keys.
Since users are tied to their specific organisation... the cert/key for the User, is also the cert/key for the organisation tied directly to that user.  They are essentially the same thing.

#### The Private Key for an Organisation

The private key for the organisation is never actually stored as part of the organisation.  It is instead stored and used by **each** the users who have access to the organisation.

#### The Public Key for an Organisation

The public key (certificate) is stored as part of the organisation, and actually potentially available publicly.  If it is published publicly it can be used to request access to the organisation.  If not made publicly available, then users would need to be Invited to the organisation.

The public key is also used for external parties to encrypt the contents of data, and submit it to the Organisation.

> An example of this would be where you have an automated system that builds up new servers.  As part of that process it generates a random new password for the root account.  It encrypts that password using AES and the Public cert of the organisation, and sends it to PIT to store.  This allows for it to be communicated and stored without ever knowing the Private key of the organisation.


## Recovery

In the obscure chance that a major change is applied to an organisation that has damaged it severely, a backup of the data for that organisation could be restored.  This relies on backups being formed in the first place, but each user would also have to initiate a restructure of the organisation from their point of view.  This would be drastic, but possible.  This will be a tricky thing to implement, but needs to be achieved.

> Why the restructure?

When an organisation is restored from a backup, the database itself will not be updated. The latest data-pack for the organisation will likely no longer be there (because a restore removed it).   A user of the organisation will need to initiate a recovery.  Their own private data packs of the organisation will retain some history... so it will go back through looking for a datapack that exists.  Once it finds that, it will adjust things if needed.  

See:
* [Entries](Entries)
* [Process Queues](ProcessQueues)
* [Packet Chains](PacketChains)

