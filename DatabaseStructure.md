# Database Structure

Since we will be storing some essential information in a database, we will design it here.

## Users

Not much of the users details is stored in the database, but does need a way to point to the main Organisation of that user (OrgHash).  That organisation is what links to the other shared organisations.  When a change is made for the user, a new Org pack is generated, and submitted to the system.  

```
-- UserID  - this is used only internally for simpler database operations.  It is not sent to the user, or used by the user.
-- OrgHash - is the identifying hash of the organisation.
CREATE TABLE Users (
  UserID INTEGER UNIQUE PRIMARY KEY,
  IDHash STRING UNIQUE,
  Guard STRING,
  GuardHash STRING,
  RecoveryPack STRING,
  PublicKey STRING,
  OrgHash STRING
);
```

## Organisations

[Organisations](Organisations) are similar to Users, but have no requirement to maintain recovery information.  So the main information is stored in other users packs.  However, there is occasions where organisations want some information made public, and that will be maintained in the database.  None of it should be considered private or sensitive.  Only information that would be safe to go to the "Public" would end up here.  The OrgPack field indicates the latest pacxk that contains the Organisation structure.

** NOTE: When the organisation is updated, it must provide the OrgPack of the existing org.  This will be used to detect when multiple people are making changes at the same time.  If the existing OrgPack is the same as the one provided, it will be replaced by the new pack.  It is expected that the replacement org pack will contain a reference to the one being replaced, so that the history of the organisation can be utilised.  In other words, each new org pack will point to the previous one it replaced.

```
CREATE TABLE Organisations (
  OrgID INTEGER UNIQUE PRIMARY KEY,
  OrgHash STRING UNIQUE,
  OrgPack STRING,
  PublicKey STRING
);
```

## Organisation Targets

[Organisation Targets](OrgTargets) are for submitting content to an organisation without being a member of the organisation.  Targets are specifically established.  An organisation can have multiple targets.   The information about what to do with that target, is inside the organisation and not visible to the server, so this just details the endpoints that is needed publicly to accept requests for it.

```
CREATE TABLE OrgTargets (
  OrgTargetID INTEGER NOT NULL PRIMARY KEY,
  OrgID INTEGER,
  Target STRING
);
```


## Process Queues

[Process Queues](ProcessQueues) are when some entity that doesn't have access to an organisation is sending a request to be performed on it.

```
CREATE TABLE ProcessQueues (
  OrgID INTEGER,
  CreateTime DATETIME,
  PackID STRING,
  SessionID STRING DEFAULT NULL,
  ProcessTime DATETIME
);
```


## Messages

See [Messages](Messages).

```
-- PackID is the pack hash.
CREATE TABLE Messages (
  MessageID INTEGER UNIQUE PRIMARY KEY,
  UserID INTEGER,
  CreateTime DATETIME,
  PackID STRING,
  ProcessTime DATETIME
);
```



