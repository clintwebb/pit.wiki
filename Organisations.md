# Organisations

> NOTE: The term Organisation is just a way of grouping items that are isolated in some way.  We could also use the term Zones.

Organisations are just a mechanism to group information and make it available to authorised members of that organisation.
It could be of a team, of a project, or of an actual organisation... the real world group is irrelevant, but within the product, it represents an isolated structure.

Users can be members of different organisations, but organisations themselves do not have any interactions (for now).
There is currently no information shared between organisations, and there is no hierarchy of organisations.  However, it is possible to implement it so that one Organisation automatically provides access to another Organisation. 

A user to the system can create an organisation.  However, the organisation isn't specifically tied to that user, other than that user created it, therefore they would start out having access to it, and can invite/allow others to access that organisation.   The person who created the Organisation can also be removed from it.  Everyone who has access to the organisation, actually has full control of it.

On a side note, each users Personal structure that was setup when they created the account, is, in itself, an organisation.  Behaves the same way, but is created automatically for the user.  In order for someone to access another organisation, it needs to be linked to the users primary organisation (meaning they now have access, and that access is stored in the users primary organisation).

Note that anyone given access to an organisation, will have full control of that organisation.  They have the technical means to make any changes.


## Layered Organisations.

It might be possible to add another organisation to an organisation.   
Example:
You might have three organisations.  Production, Testing, Development. You may want to give Developers access to the Testing and Development orgs, but not to the Production org.  Each user, could be given access to each org independently... but could also set it up so that the Production Org has access to the Testing and Development orgs.  Once a user is given access to Production, they can see the keys to access the Testing and Development orgs, and they would get added automatically to their orgs list.  This could get a little complicated, but would allow a layered approach.
By adding a user to a specific Org, they automatically get access to the other orgs that the specific org has access to.
This also means, that anyone who has access to the an org, could technically add it to another Org.  So individual people wouldn't be added, but another Org would be added.  Will have to think about this more.

## Shared Information

When a user joins an organisation, all members of that organisation will be informed of the member.  They will have the userhash, as well as the username (normally an email address).  By joining an Organisation, the user is giving away some of their identifying information.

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


## Organisation Storage

The structure of the organisation will be in a single pack.  This will contain all the groups (folders), and all the elements within.  However, the actual data will be stored in their own individual packs.

This means there will be one single encrypted chunk of data that contains all the information.

As an example, it would look something like this:

```
{ 
  orgid: "hasgsa6safgsav3n",
  settings : {
    orgname: 'Some Organisation'
  },
  members: [ 
    { name: 'Bob Holly', id: 'ab312ab34b12' },
    { name: 'Mary Grover', id: '8as7sahasdbads' }
  ],
  groups : {
    'Webservers': {
      groups: {
        'main': {
          groups: {}
          entries: {}
        }
      },
      entries: {
        'www.example.com': { type: 'certificate', pack: "avsjswad76767213b12h" },
        'admin@database': { type: 'credentials', pack: "hbgasjhvbdsajhvbdas" },
        'webmaster@': { type: 'credentials', pack: "8s76dssd7fh543543ef9" }
      }
    }
    'Databases': {
      groups: {},
      entries: {}
    }
  },
  updated: { 
    date: '2021-07-13 18:45', 
    by-id: 'ab312ab34b12',
    summary: "Removed Group 'Frederick'",
    nextpack: 'hag123gfk3hg54kj5665gh'
  }
}
```

## Organisation Front-end handling

When the user logs in, they are automatically given the current orgpack for their account.  If they are members of other organisations, then the details of the other orgs are in their main orgpack, which will then trigger a request for all the other orgpacks.  


See:
* [Entries](Entries)
* [Process Queues](ProcessQueues)
* [Packet Chains](PacketChains)

