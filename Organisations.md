# Organisations

Within the PIT product, Organisations are just a mechanism to group information and make it available to authorised members of that organisation.
It could be of a team, of a project, or of an actual organisation... the real world group is irrelevant, but within the product, it represents an isolated structure.

Users can be members of different organisations, but organisations themselves do not have any interactions.
There is no information shared between organisations.  There is no hierarchy of organisations.

A user to the system can create an organisation.  However, the organisation isn't specifically tied to that user.  However, since that user created it, then they would start out having full rights to it.

On a side note, each users Personal structure that was setup when they created the account, is, in itself, an organisation.  Behaves the same way, but is created automatically for the user.  In order for someone to access another organisation, it needs to be linked to the users primary organisation (meaning they now have access, and that access is stored in the users primary organisation).

## Encryption of Data

### Public and Private Keys.

There is a Private/Public key pair, and that is used to encrypt and decrypt the packing keys.
Since users are tied to their specific organisation... the cert/key for the User, is also the cert/key for the organisation tied directly to that user.  They are essentially the same thing.

#### The Private Key for an Organisation

The private key for the organisation is never actually stored as part of the organisation.  It is instead stored and used by the users who have access to the organisation.   Note that this is provided to potentially EVERYONE who has even the slightest access to the organisation (other than Public, which is slightly different).  Even people who only have READ access to only 1 item in the Organisation, will have access to the private key for the organisation.  However, actual data is not stored at the organisation level, but at the Group levels.

#### The Public Key for an Organisation

The public key (certificate) is stored as part of the organisation, and actually potentially available publicly.  If it is published publicly it can be used to request access to the organisation.  If not made publicly available, then users would need to be Invited to the organisation.

The public key is also used for external parties to encrypt the contents of data, and submit it to the Organisation.

> An example of this would be where you have an automated system that builds up new servers.  As part of that process it generates a random new password for the root account.  It encrypts that password using AES and the Public cert of the organisation, and sends it to PIT to store.  This allows for it to be communicated and stored without ever knowing the Private key of the organisation.

## Access Levels

Since in most cases, people using this product, will likely be granting full (or almost full) access to everyone they have in the organisation.  Therefore it is unlikely that people will be wanting more granular control of a product of this nature, so will not increase the complexity.

Generally, at least for the initial development of this product, anyone granted access to the organisation will have full control of everything within it.

See:
* [Entries](Entries)
* [Process Queues](ProcessQueues)
* [Packet Chains](PacketChains)





