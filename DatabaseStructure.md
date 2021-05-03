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






