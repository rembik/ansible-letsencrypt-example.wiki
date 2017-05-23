**`Pre-Setup`**

#### 1. Generate and import private key pair
Generate private key pair on Ansible Control Machine:
<pre-formatted>

    $ mkdir /opt/letsencrypt/provision/.ssh
    $ chmod 0700 /opt/letsencrypt/provision/.ssh
    $ ssh-keygen -t rsa -b 4096
    Generating public/private rsa key pair.
    Enter file in which to save the key (/root/.ssh/id_rsa): /opt/letsencrypt/provision/.ssh/utm.domain.tld
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:

</pre-formatted>
Add public key to the Sophos UTM list of authorized SSH keys on Sophos UTM - Webinterface.

#### 2. Import Lets's Encrypt CA certificate
Download the active intermediate certificate from [Let’s Encrypt Authority X3 (IdenTrust cross-signed)](https://letsencrypt.org/certs/lets-encrypt-x3-cross-signed.pem) and import it to the Sophos UTM list of trusted certificate authorities.

**`Setup/Certificate Process`**
<pre-formatted>

    $ ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup,certificate

</pre-formatted>

**`Post-Certificate`** 

#### 3. Import signed certificates
Now initial import the certificates which should be deployed to Sophos UTM on the Webinterface.

#### 4. Get Certificate References
Logon Sophos UTM with root privileges to list all host and CA certificates:
<pre-formatted>

    $ /usr/local/bin/confd-client.plx get_objects ca host_key_cert

    $ /usr/local/bin/confd-client.plx get_objects ca verification_ca

</pre-formatted>

It should contain something similar to this for every domain certificate which offers us the `ref`=REF_CaHosDomaintLet and `ref_ca`=REF_CaVerLetsEncryAutho of the domain 'domain.tld':

<pre-formatted>

                        'meta' => 'REF_CaMetCdeStsacLdres',
                        'name' => 'domain.tld'
                      },
            'hidden' => 0,
            'lock' => '',
            'nodel' => '',
            'ref' => 'REF_CaHosDomaintLet',
            'type' => 'host_key_cert'
          },
          {
            'autoname' => 0,
            'class' => 'ca',
            'data' => {
                        'ca' => 'REF_CaVerLetsEncryAutho',
                        'certificate' => 'Certificate:

</pre-formatted>

Finish the domains `ref` and `ref_ca` configuration for Sophos UTMs Ansible inventory file.

**`Deploy Process`**

<pre-formatted>

    $ ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>
