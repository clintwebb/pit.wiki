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

See [Database Structure](DatabaseStructure)

## Packs Storage

When an item of data is encrypted client-side and sent to the server to maintain, all it contains is a OrgID, PackID, Key and Data
But the system itself wont actually store anything else about it.  The actual relevant information is actually encrypted and included in the 'Data'.




> Should Organisations data be separate?

Yes.  Since there are likely scenarios, where the maintainer of the system might want to reduce wasted storage, and remove Organisations that are no longer in use, we will need to have some mechanism to be able to do this.   In an ideal world it would be nice to have all the actual Packs bunched together so that if people did get a hold of it, they wouldn't be able to know which belong to specific organisations.  But that is likely to cause maintenance issues, and in most cases, these systems will be implemented internally within companies, and you could assume that all the data is actually for that whole company.  This may be adjusted in the future, but for now, less important.  

Real world examples of this, since each individual user also has an Organisation... the administrators, may decide to delete the organisations of Users that are no longer within the company.  Unless we could decrypt the users Data Packs, we wouldn't know which ones to remove and they would stay there forever.


### Storage mechanism and interface

Since the client-side will be talking to the server, and asking the server to deliver packs, this is actually fairly simple and straightforward.  The programming would not be very difficult, but would need to lookup some data.

This could actually easily be done with bash and sqlite3, so that way no other programming infrastructure is required (like python, node, etc...).

#### Sqlite from bash

Fairly simple, here is a simple function

    # This query function will allow us to perform an operation, but wait for 20 seconds if the file is locked.
    function query() {
      sqlite3 -init <(echo ".timeout 20000") $DB_FILE "$1" 2>/dev/null
    }

It is important to note, that a solution implemented this way, is for periodic use.   It would not work well under significant load.  Although, the system itself should not actually need to query or change the database often.  Almost all the heavy lifting is just storing and retrieving encrypted packs.

And this would be used, simply...

    function create_settings_table() {
      query "CREATE TABLE Settings (Name TEXT UNIQUE, Value TEXT DEFAULT NULL);"
    }
              
    function set_setting() {
        local NAME=$1
        local VALUE=$2
        local VVAL=$(query "SELECT Value FROM Settings WHERE Name='$NAME';")
        if [ -z "$VVAL" ]; then
                # No Setting.
                query "INSERT INTO Settings (Name, Value) VALUES ('$NAME', '$VALUE');"
        else
                query "UPDATE Settings SET Value='$VALUE' WHERE Name='$NAME';"
        fi
    }

    function get_setting() {
        local NAME=$1
        local VALUE=$(query "SELECT Value FROM Settings WHERE Name='$NAME';")
        echo "$VALUE"
    }

And those functions can be used like

    # Get Download Path
    local DPATH=$(get_setting "DownloadDir")

Rather simple.
The 'query' function can be used to INSERT, UPDATE, DELETE, SELECT... etc.
The only caveat, is that to make it very easy to manage... design the database so that in most (if not all) cases, the system would only need one result from a query.  If you make the query return two columns for example, you then need to be able to parse the entire row returned to determine those values.

It becomes even more complex to process, when expecting (or receiving) more than one row of a result.

So far in every implementation where I have used this, I have been able to design the system so that in each operation only expect one value as a result.


## Archived and Cached data
In some implementations, the amount of data stored might be significant, but the data that is accessed and used might be very small.  It might be more cost beneficial, to have the main active data stored on a fast system, but the older data that is rarely access, placed in some cheaper (but probably slower) system.  In a situation like this, you could have a cached file-system layer.  There are multiple ways of implementing such a solution.  It could be done at an OS layer, or more likely with a separate call-back operation.  This will be done when the system attempts to open a file, but it is not immediately in the file-system, it calls a separate script which then looks in the backup storage to obtain the file.   There may be some timeout issues to contend with.

An example of a script to perform this, might be that every week all the current data is zipped up in a compressed archive.  When files are requested but not found, it will extract those files from the zip file.   


