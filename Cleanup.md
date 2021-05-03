# Cleanup

Because of the obscure and secure nature of the service, it is very difficult for the server to perform any cleanup operations.  So it will have to co-ordinate with the users of the Organisations.

We could have it so that after a certain length of time, we pop up a notice to the user, asking them to consider intiating a clean-up.

Basically this will at the browser level, go through the organisation structure, and all the Entries, to find all the actual Packs that should be stored, generating a list.  Whilst doing this, the user may have selected to prune historical entries, and also potentially remove expired entries.  The user could pre-select these choices, or it could be a wizard.

The browser then sends this list to the server, which may also include directives to remove packs.

The server will then also go through it's filesystem for that organisation and report back any packs that it has, that were not on that list 
The user would then have the option of inspecting to Pack to see if it has information of value.

There shouldn't be orphaned packs, but it could be a result of failed code, or restored backups, etc...
