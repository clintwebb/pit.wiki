# Backend Storage

This service is providing secure and safe storage of sensitive information... but how could we do that, especially if we are hosting the solution on a cloud platform, or some environment we cant ensure physical or virtual access is restricted?

The solution is to only store information that is already encrypted.

So the the 'Server' that is running the service, will have absolutely no ability to access the sensitive information.  It has no ability to decrypt it on behalf of the users.   All of that is done client-side.

So the backend storage, is actually very very simple.   We need to store chains of blocks of data.  the data is encrypted, so we have no actual ability to look into what is in the data.  We cannot lookup a database, and return the structured data to the user.   

To make things efficient, there will be some manner of data that is stored, but that will be minimal 

## Structured Storage

So that the system can work efficiently, there is some tracking of the various Blocks that needs to be performed.

* UserID and their Primary Organisation (access to other organisations will be included in their primary organisation), and also account recovery packets.
* 'Public' information for the Organisation (eg, primary contact, authorization contact, etc.), 



## Packs Storage

When an item of data is encrypted client-side and sent to the server to maintain, all it contains is a OrgID, PackID, Key and Data
But the system itself wont actually store anything else about it.  The actual relevant information is actually encrypted and included in the 'Data'.

> Should Organisations data be separate?

Yes.  Since there are likely scenarios, where the maintainer of the system might want to reduce wasted storage, and remove Organisations that are no longer in use, we will need to have some mechanism to be able to do this.   In an ideal world it would be nice to have all the actual Packs bunched together so that if people did get a hold of it, they wouldn't be able to know which belong to specific organisations.  But that is likely to cause maintenance issues, and in most cases, these systems will be implemented internally within companies, and you could assume that all the data is actually for that whole company.  This may be adjusted in the future, but for now, less important.  

Real world examples of this, since each individual user also has an Organisation... the administrators, may decide to delete the organisations of Users that are no longer within the company.  Unless we could decrypt the users Data Packs, we wouldn't know which ones to remove and they would stay there forever.




