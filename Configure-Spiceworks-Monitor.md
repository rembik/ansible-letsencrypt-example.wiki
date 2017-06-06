**`Pre-Setup`**

#### 1. Ensure `keytool` is available via CLI
* Install [Java Runtime Environment (JRE)](http://www.oracle.com/technetwork/java/javase/downloads/index.html) >= 1.6 on remote host

* Add JRE binaries directory path (e.g. C:\Program Files\Java\jdk1.8.0_131\bin) to `Path` environment variable on remote host

#### 2. Optain keystore password
* Open C:\Program Files\Spiceworks\Network Monitor`\app\conf\server.xml` and find ﻿`keystorePass="<yout_keystore_password>"`

**`Setup/Certificate Process`**
<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup,certificate

</pre-formatted>

**`Deploy Process`**

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>