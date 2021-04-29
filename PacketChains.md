# Packet Chains

When an organisation is first started the initial Chain is started.  Each change to that layer of the organisation is added to that Chain.   So the initial entry in the chain is essentially given a UID.  The very top of the chain (the latest change) is marked in the meta data for the organisation.

To provide a simplified example.... (the ID's shown here are small for example, but in reality they will be very large numbers)

New organisation started.  Everything within an organisation is seperated into Groups.  The root of the organisation is its own group though, and it is always group 0.

A new base entry is created which has the information about the organisation.  Such as its name, links to corporate sites, security warnings for users, etc...  When


## Side-packs, nested-packs, or chain-skipping.

> What is the best?

Since we are using a chain of data packs to form a complete unit, but we also have security layering... the original intention was that a Pack included a reference to the next pack in the chain.  Each group would basically just point to the top pack in the system.. and we can follow the chain from pack to pack.  However, if each pack is encrypted by differing access-layer keys, then how would a lower-access User follow the chain?   We have a few solutions.

### Side-packs

In this solution, the PacketChain will contain Packs that are encrypted at the Lowest access level. The pack will contain basic meta-information.  If however, the information needs to be secured at a higher level, then an additional pack with that information is created, and the main pack references it.   This means that anyone with any access level (that is granted within the group) can iterate through the PacketChain, and also know about things they might not have specific access to (but they could ask for escalated access).

### Nested-packs.

This solution would be similar to Side-packing but implemented slightly differently.  In this case, the Meta pack in the chain will contain the key and data that is encrypted at a higher level.  It would basically be the same, but would provide some system efficiencies.  In the side-packing scenario, it would be stored as 2 files on the system, which is likely wasting space, and would also require a second request to the system.  The disadvantage is that just processing the chain, would therefore mean downloading all the entire data of the chain, which could result in network performance, and browser performance problems.   They could be inter-changeable though... small items could be nested, but items that exceed a set threshold might be instead side-packed.

### Chain-skipping

This solution would be more desirable when wanting to ensure that lower-access Users dont even know that the higher level entries exist in the system.  This would be implemented, by the Group maintaining multiple heads... one for each Access Level.  And each pack itself will need to point to the very next entry in the chain for that particular level.  This would probably provide for a more efficient method as far as storage and network, but would require a lot more maintenance of the chain.  This would be exceedingly problematic for situations where the Organisation has a lot of access levels.

One thing to note, is that when a new Entry is made in the chain, all the heads of that Access Level and higher will need their heads adjusted to point to that chain.  The pack itself will have all the next-links basically being a copy of the previous 'heads'.






