**`Pre-Setup`**

* Make sure [Java Runtime Environment (JRE)](http://www.oracle.com/technetwork/java/javase/downloads/index.html) >= 1.6 is installed on remote host

* Make sure JRE binaries directory path (e.g. C:\Program Files\Java\jdk1.8.0_131\bin) is added to `Path` environment variable on remote host

**`Setup/Certificate Process`**
<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup,certificate

</pre-formatted>

**`Deploy Process`**

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>