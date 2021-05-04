System to store and manage Private Key Infrastructure.

Make it easy for admins to renew certificates (generating and storing keys, generating CSR's, and storing signed public certificates).



Since it would be good to have all the certificate manipulation done in the browser, there are some resources to use

* https://stackoverflow.com/questions/20067182/javascript-forge-crypto-library-recreating-public-and-private-keys-for-later-re
* https://stackoverflow.com/questions/36213323/decrypting-cryptojs-aes-data-with-passphrase-in-forge-js
* https://digitalbazaar.github.io/forge/
* https://github.com/nodejs/node/issues/15116
* https://github.com/digitalbazaar/forge
* https://indico.egi.eu/event/1994/contributions/2712/attachments/2861/3507/UsingJSforCSRsViaSSL.pdf
* https://github.com/PeculiarVentures/csrhelp
* https://pkijs.org/
* https://stackoverflow.com/questions/44299096/create-csrcertificate-signing-request-using-javascript-at-client-side
* https://security.stackexchange.com/questions/106257/alternatives-to-htmls-deprecated-keygen-for-client-certs/107173#107173
* https://stackoverflow.com/questions/9197484/generating-client-side-certificates-in-browser-and-signing-on-server


The general idea is that sensitive data is stored on the server encrypted, but the server itself has no way of decrypting it.  The decryption happens at the browser end where the logged in user has the ability to decrypt the data.   The Private keys for a certificate and the CSR is then able to be generated locally, and then stored encrypted.



This means that if the server itself is compromised they do not have access to the data.



