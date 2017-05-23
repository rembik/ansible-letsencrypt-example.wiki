### Import Lets's Encrypt CA certificate
https://letsencrypt.org/certs/lets-encrypt-x3-cross-signed.pem

### Create future certificates

### Get Certificate References
<pre-formatted>

    $ /usr/local/bin/confd-client.plx get_objects ca host_key_cert

    $ /usr/local/bin/confd-client.plx get_objects ca verification_ca

</pre-formatted>