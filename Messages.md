# Messages

There will be cases where something that happens in an organisation will need to be relayed to all the members of the [Organisations](Organisations).  A typical example will be when a user is being removed.  When that happens, essentially a brand-new organisation is created with all the information re-encrypted and copied over to it.  While this is happening, anyone else who tries to access the organisation will be asked to wait until it has finished processing.  When it has finished, a message will be sent to all the remaining members of the organisation, providing the details needed to access the new organisation.  If the user didn't attempt to access it while it was transferring all the data to the new organisation, they wouldn't even notice anything is different.

Each message is encrypted with the Public Key of the User receiving the message.   The actual contents of the message is only able to decrypted by that user. 

Note that the Packs that have the actual message data, will be stored in a Messages folder, and not inside a particular Organisation.

## Organisation Invite

When someone in an organisation invites another user to the organisation, the recipient will receive a message.  

## Organisation Transfer

## Organisation Removal

When a user has been removed from an Organisation, they will be informed.  

