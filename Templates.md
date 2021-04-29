# Templates

One commonly utilised feature of most PKI solutions is the ability to generate CSR's from templates.  This will also be provided in this system.

When adding new Entries to a Group, the type of Entry is selected.  A CSR itself can be entered, but can also create a template for future CSR's that will be generated.

In addition to that, templates can be Layered.   A template can specifiy to use another Template as a base, and will use items from the base unless they are over-ridden by data for this template.

Included in teh template will be all the information required to create a new KEY and CSR.  In many cases people create new keys for each certificate (that will be the default), but in some cases, that is not required, so teh template can specify that a new key should be generated (and its specifications).

SAN's can also be included in the CSR template.  This would be useful for people to maintain the list of SAN's without having to also maintain that elsewhere.   Some CA's will only allow SAN's to be added to the cert while applying for the cert, but the CSR itself can also contain the SAN's so that is not necessary.