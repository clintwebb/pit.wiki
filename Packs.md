# Data Packs

Every element within the system is essentially a pack of data (in most cases JSON).
These Data Packs are chained together to form essentially a logbook of information.
Each data pack is encrypted.  The keys chosen to encrypt the data pack depends on the level of access that it is limited to.

Almost everything is maintained by pairs of Private/Public keys.

Packs are almost always contained within either a Process Queue or a Store.

Packs are essentially also what [Packet Chains](PacketChains) are made up of.

To improve performance, changes to the data within an organisation, would be combined into a single pack wherever appropriate.  It could also merge packs together, to reduce wasted space and interactions.  We do not want the browser to have to make thousands of queries to the server, in order to get the information, plus it takes effort to encrypt and decrypt the packs, so dont want to do that over and over.

## Stored Contents

The internals of the Pack is a JSON structure that the browser will use... but the stored Pack on the server has no knowledge of what is actually in the Pack.   The Pack is stored simply as a JSON structure with a key (that is encrypted), and the data itself (also encrypted)

Note that data will be compressed using a compression algorithm to also save space.

It would basically look something like this:

```
pack: {
  pid: "^%SHJSGDSD^661`2356GHG"
  key: "ABKDJJDFLSKNDFKHBSDFLJNSKDBCFKJBFDFdsf"
  data: "KABSDJHN:LASMDOHBAD:FNASHDBFK:JSDFKHSLFKJ(*&DSYFTSDF&GSDF^#T(_*J)J(_&HF(_SHF*&D6g7y08hg1928hiu*&G)*^G*F"
}
```

That is just a made-up example.. but is essentially what each pack would look like when downloaded.


# Sending packs to the server

To ensure that the pack is valid, and part of an organisation (and not just some random data filling up our services), we do need to validate it.

Every pack is actually part of an organisation... including the main pack itself.  So when Packs are sent by the browser, they indicate which organisation it is for, and will also generate a signature of the data in the pack, and include that with the pack.

The server can therefore use the stored public key to verify that whoever is submitting that pack for the organisation actually has the private key to sign it.


## Example

To simulate how the private/public keypairs are used to encrypt and decrypt the data, this example of encrypting files is essentially the same process.

https://raymii.org/s/tutorials/Encrypt_and_decrypt_files_to_public_keys_via_the_OpenSSL_Command_Line.html

in summary to encrypt the packet
1. extract the the public key from the applicable certificate
1. generate a random key
1. encrypt the data packet with the random key
1. encrypt the random key with the public key
1. supply the encrypted random key, and the encrypted packet.


to decrypt the packet.
1. decrypt the encrypted random key using the applicable private key.
2. decrypt the encrypted packet with the decrypted random key.



