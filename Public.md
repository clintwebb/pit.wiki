# Public

It is quite normal for some Key infrastructure systems to have a need to make things available publically.
An example of this might be an internal CA that they are exposing to external parties... so they need the CRL's available, as well as the Public Certs.

Anything that is made available to the public will be able to be downloaded by a URL.
Note that in most cases, the meta-data itself will not be made available, but only the content.

It should also be noted, that only things very specifically marked as publically available, will be made public.


When originally planning the archeticture for this project, it was intended that a special Layer would be used for encrypting Public data, but after thinking about that... its not really necessary.  When information is added, it should be maintained with the access level of those maintaining the information, but if it is marked for public, then the decoded raw information will be placed in a seperate location, and will be delivered as needed.

Doing it this way, will reduce a whole layer of unecessary encryption.. especially if a Group has a large amount of items...
