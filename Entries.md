# Entries

Entries (or Entry) is a singular item that might comprise of multiple parts.  For most cases, we are talking about Certificates, so an Entry might have a Public Certificate, CA Chain, Private Key, CSR template, Implementation Instructions, Implementation Scripts, Triggers, other Data.

Since entries can be [chained](PacketChains), It can even contain historical information .  This means it might have multiple versions of a certificate and key.

Since it can contain a combination of these things (and potentially others), it will be loosely referred to as a single item, but things inside it, can also be uniquely identified also.

Note that when storing a certificate, the user will generally "upload" a PEM or p12 file, which may or may not contain the CA Chain.   But when the system examines it, it can look at the signing identifiers, and look within the organisation (this the user has access to), to find the CA Chain.  Internally it will then indicate that there is a link between the certificate and the signing certs.  This means that users will be able to look at a CA, and see what certs in the system were signed by it.  Useful especially when the CA is being deprecated.

Entries will be represented as a JSON object when unpacked in the browser.  It would have been referenced by an [Organisation](Organisations) structure.

> AN example of a certificate entry might be something like this:

```
{
  name: 'www.example.com',
  type: certificate,
  parts: {
    created: "some date",
    csr: "base64 encoded CSR file",
    private-key: "base64 encoded Private key file in PEM format",
    certificate: "base64 encoded signed Certificate",
    expires: '2022-01-16',
    template: { 
      ... the CSR template requirements for generating new CSR's
    },
    instructions : { url: "https://some.instructi.ons/go/here" }
  },
  nextpack: 'packid of the pack that existed before this last update'
}
```

> Another example, but of a credential entry might be:

```
{
  name: 'Barnies Pet Store Website',
  type: credentials,
  parts: {
    created: '2020-04-23',
    username: 'bob@bobbins.com',
    password: 'xsd8udfs98udsffd',
    url: "https://www.barnies.com/",
    expires: null,
    notes: 'some notes',
    attributes: [
      { key: 'family pet', value: 'boggles' },
      { key: 'mothers maiden name', value: 'Hoover' },
      { key: 'favourite snack', value: 'chocolate' }
    ],
    attachments: [
      { name: 'instructions.txt', pack: '18dgdshsdh23nb34hbh345n45hb5' },
      { name: 'reciept-2020.pdf', pack: 's8sad76dsfhnfsd7fdsfds7sfd9f' }
    ]
  },
  nextpack: 'packid of the pack that existed before this last update'
}

```


