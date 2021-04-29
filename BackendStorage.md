# Backend Storage

This service is providing secure and safe storage of sensitive information... but how could we do that, especially if we are hosting the solution on a cloud platform, or some environment we cant ensure physical or virtual access is restricted?

The solution is to only store information that is already encrypted.

So the the 'Server' that is running the service, will have absolutely no ability to access the sensitive information.  It has no ability to decrypt it on behalf of the users.   All of that is done client-side.

So the backend storage, is actually very very simple.   We need to store chains of blocks of data.  the data is encrypted, so we have no actual ability to look into what is in the data.  We cannot lookup a database, and return the structured data to the user.   

To make things efficient, there will be some manner of data that is stored, but that will be minimal 