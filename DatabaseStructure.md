# Database Structure

Since we will be storing some essential information in a database, we will design it here.

## Sessions

Each browser [session](Sessions) will be unique and provide an extra layer of encryption.

```
CREATE TABLE Sessions (
  SessionID INTEGER UNIQUE PRIMARY KEY,
  Expire DATETIME,
  ExpireRenew INTEGER DEFAULT 600,
  ServerKey STRING,
  ClientKey STRING
);
```

## Users

Not much of the users details is stored in the database, but does need a way to 

```
-- UserID - this is used only internally for simpler database operations.  It is not sent to the user, or used by the user.
CREATE TABLE Users (
  UserID INTEGER UNIQUE PRIMARY KEY,
  Guard STRING,
  RecoveryPack STRING,
  OrgPack STRING
);
```

## Organisations

[Organisations](Organisations) are similar to Users, but have no requirement to maintain recovery information.  So the main information is stored in other users packs.  However, there is occassions where organisations want some information made public, and that will be maintained in the database.  None of it should be considered private or sensitive.  Only information that would be safe to go to the "Public" would end up here.

```
CREATE TABLE Organisations (
  OrgID INTEGER UNIQUE PRIMARY KEY,
  OrgPack STRING,
  PublicKey STRING
);
```

## Organisation Targets

[Organisation Targets](OrgTargets) are for submitting content to an organisation without being a member of the organisation.  Targets are specifically established.

```
CREATE TABLE ProcessQueues (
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

