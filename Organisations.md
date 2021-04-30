# Organisations

Within the PIT product, Organisations are just a mechanism to group information and make it available to authorised members of that organisation.
It could be of a team, of a project, of an actual organisation... the real world group is irrelevant, but within the product, it represents an isolated structure.

Users can be members of different organisations, but organisations themselves do not have any interactions.
There is no information shared between organisations.  There is no hierachy of organisations.

A user to the system can create an organisation.  However, the organisation isn't specifically tied to that user.  However, since that user created it, then they would start out having full rights to it.

On a side note, each users Personal structure that was setup when they created the account, is, in itself, an organisation.  Behaves the same way, but is created automatically for the user.  In order for someone to access another organisation, it needs to be linked to the users primary organisation (meaning they now have access, and that access is stored in the users primary organisation).

## Encryption of Data

### Public and Private Keys.

There is a Private/Public key pair, and that is used to encrypt and decrypt the packing key.
Since users are tied to their specific organisation... the cert/key for the User, is also the cert/key for the organisation tied directly to that user.  They are essentially the same thing.

#### The Private Key for an Organisation

The private key for the organisation is never actually stored as part of the organisation.  It is instead stored and used by the users who have access to the organisation.   Note that this is provided to potentially EVERYONE who has even the slightest access to the organisation (other than Public, which is slightly different).  Even people who only have READ access to only 1 item in the Organisation, will have access to the private key for the organisation.  However, actual data is not stored at the organisation level, but at the Group levels.

#### The Public Key for an Organisation

The public key (certificate) is stored as part of the organisation, and actually potentially available publicly.  If it is published publicly it can be used to request access to the organisation.  If not made publicly available, then users would need to be Invited to the organisation.

The public key is also used for external parties to encrypt the contents of data, and submit it to the Organisation.

> An example of this would be where you have an automated system that builds up new servers.  As part of that process it generates a random new password for the root account.  It encrypts that password using AES and the Public cert of the organisation, and sends it to PIT to store.  This allows for it to be communicated and stored without ever knowing the Private key of the organisation.

## Access Levels

Access Levels and Rights are designed for simplicity.  Since in most cases, people using this product, will likely be granting full (or almost full) access to everyone they have in the organisation, or they might layer it very simply (this group has full access, this other group has partial access).   Since it is unlikely that people will be wanting more granular control of a product of this nature,

This can also be generically referred to as rights, but Rights and Access levels are seperate and can be changed within an organisation.
The rights themselves are pretty static, but the Levels and the rights associated with Levels can be customised per the Organisation.


See:
* [Rights](Rights)
* [Entries](Entries)

The access levels configured within an organisation only apply to within that organisation.

Access Levels are Linear only.  Internally they are referenced only by a number.

An example of a likely Level structure might be.

* (1)  Manager
* (10) Admin
* (20) Developers
* (30) Customers
* (90) Public

From this example, can see that the number doesn't have to be sequential, and a 'name' can be applied which helps identifying it.

So if user Bob is given (1), they will essentially have full access to everything.

If there is a Group (of data), that has various Rights structured, we will call this example MAIN.
* Can create Entries: (10)
* Can view Certificates: (30)
* Can create new CSR's from existing template (10)
* Can view Private-Keys: (10)
* Can update Certificates: (10)
* Can add Data: (20)
* Can view Data: (20)

Any new groups created under this MAIN group, will enherit the values from the MAIN group.  It will actually be stored as '0'... so if the MAIN group is changed, it will automatically also apply to any sub-groups within it, unless they were customised with different values.

Note that the Access Levels and Rights can only be applied to a Group.  Individual entries within that Group do not have the ability to be restricted differently to the other entries in the Group.

So Bob has full access to everything in MAIN, because his Access Level is less than the ones specified for each right.

So say Bob adds someone else, Terry to the organisation, and gives them Admin (10) level access.   Terry also has the same access as Bob for the MAIN group, because he is 10, and all the Rights are given to level 10 or more.

Another person, Linda is added to the organisation.  She is a Developer.  So she is given Access level 20 (in her link to the organisation).  Note that an account does not have different access Levels.  They only have 1 access level.  Because Linda is a Developer, with Access level 20, she has access to view the Certificates, and can also add and view Data.  Data is non-specific information that is stored in an Entry.  Because Linda has access level 20, she will not be able to create new entries in MAIN, nor can she generate new CSR's, view private keys, or update the certificates.  This places a level of control over changes made, but still allowing people to view the things they need for their work.  In this case, Linda can login to the system, and obtain the public-cert, and apply it to her project.


So now, Bob decides to add a new Group to the organisation. He puts it under Main and calls it Development
This new group inherits all the rights from the parent group.  But he makes changes, such as:

* Can create Entries: (20)
* Can create new CSR's from existing template (20)
* Can view Private-Keys: (20)
* Can update Certificates: (20)
* Can add Data: (20)
* Can view Data: (20)

In this case, the rights that weren't changed, remain at (0) and inherit the rights from the parent group.  But the ones that were specified, in this case give more control to the Developers.  They can create new entries, and generate certificates, upload the new certs, all that.  The admins also have access to those items, so nothing has changed for them.  Customers inherited the right to view the public certs, that hasn't changed.


IMPORTANT NOTE
To ensure that the right level of access is ensured, each Group will have a seperate KEY that is used to encrypt data within that group.   There is also a Private key that will sign each entry.  There will be several Keys, one for each level also.

This means that when Data is added to Development by Linda, she has access to make entries, so she is given both the decryption key, and the signing key.  So when she makes entries, it can be validated that she had the rights to do it.   However, for the MAIN group, she has access to read some values.  They were encrypted using the Level 10 key.  However, she cant create new certificate entries, because she does not have access to the Level 10 signing key.  However, again, she DOES have access to the Level 20 signing key, so can add Data to an Entry.

So to save space within the system, it is recommended to not have excessive and unnecessary Levels, or Groups... as each one will exponentially expand the number of keys required.

On a side note... the key used to encrypt the data, is the one with the READ access of that data.  In the MAIN group, the Customers Level, which is 30, can view the certificates.  So for each entry, the Certificate, will be encrypted with the Level 30 AES key for that group.  This means that anyone with a Level of 30 or less will be able to view that data.

###  How Access Level keys are stored an obtained.

There is a key specified for each Level.  When a user is added to an organisation, they are given this key.  This is actually the defining moment of actually giving them access to the organisation.   That key gives them access to the things that they can see.

Lets have an example.  We have:
* Bob (1) Manage
* Terry (10) Admin
* Linda (20) Developer
* Barry (30) Customers

We also have these access Levels.

* (1)  Manager
* (10) Admin
* (20) Developers
* (30) Customers
* (90) Public

This means that Public is the Lowest level access.  Note that Public is/can be handled a bit differently to the other levels.  See [Public](Public.md)
Note that at the time of writing this, it hasn't been decided if the Public Layer will be required or not.  We may decide to not have a Public Access layer, but instead mark particular items that should be made available to the unauthenticated public.  Those items would then have the decoded data only, added to a publically visible URL.



Starting with Linda.
She is invited to the organisation, and is given a Key.  Since she is Level 20, it is the Level 20 key.
With that key, she is able to decypt the info about the Level 20... which is includes the key for the Next Level... which is Level 30.
She can then decrypt the info packet about Level 30... which also includes the key for Level 90.  Since that is the last level, it does not have key for the next level.

This means, that anything encrypted with the Level 20, 30 or 90 keys, she can decrypt.  Anything created by a level higher than that... cannot be viewed.  She just wont have the key to decrypt it.


# Process Queues

Some automated processes, and internal tasks within the system, may not be able to be integrated directly by the account doing the work.  It may need an account with elevated priviledges to perform the work.  This is done by adding the task to the Process Queue, and when members who do have the required


# Packet Chains.

See [Packet Chains](PacketChains)





