# Packet Chains

When an organisation is first started a main Group pack is created.  This basically contains the main information and settings of the organisation, as well as the Group(folder) structure.  Whenever changes to the organisation are made, a completely new pack is created with the updated information, but contains an entry pointing to the previous Pack... so a history can be viewed.   

NOTE: When going through the chain, if a pack doesn't exist... that mostly means that it has been purged.  PacketChains are normally for historical purposes.

> Where will there be PacketChains?

Almost everywhere that a Pack exists, there is a potential within that Pack to point to a previous Pack.  This is so that people can view the history of the organisation to review changes made.

This can be done for the Main Group pack, and also for [Entries](Entries).   For example, we have an entry for a Certificate... and we update it.  The new certificates will become the certificate for that entry... but people can see look through the PacketChain to see what certificates were in there previously.

> Anything Else?

Although not for historical reasons, there is the same mechanism used for thinks like Entries... where either the amount of information is quite large, or attachments are added... where the Entry might be split into multiple packs.  This is controlled through the structure.... which might look something like this.

Embedded data in a pack (note the attachment would be encoded and compressed... this is an example)
```
entry: {
  eid: 'm65237652375423'
  attachment: 'kjdsfkjbnfkjg'
}
```

Data in a seperate pack (in this case the attachment data is in a seperate pack):
```
entry: {
  eid: 'm65237652375423'
  attachment-pack: '71267612376163517652371253'
}
```












