## Pre-configuration
### proxy-/webservers
* [[Sophos UTM|configure-sophos-utm]]

## Troubleshooting 
### Setup
#### Lexicon
* `pip install` fails when install/update dependent python libraries for Lexicon:

<pre-formatted>

    $ sudo apt-get purge python-pip
    curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
    python get-pip.py
    rm get-pip.py
    sudo apt-get install python-pip

</pre-formatted>

#### `Post-Troubleshooting`
Manually replay initial script on Ansible Control Machine:

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup,certificate

</pre-formatted>

### Deployment
#### Windows
* [Restricted PowerShell Execution Policies](http://go.microsoft.com/fwlink/?LinkID=135170) when executing PowerShell 
update-certificate scripts on Windows servers:

<pre-formatted>

    PS C:\> Set-ExecutionPolicy RemoteSigned -force

</pre-formatted>

* Make sure to set Read(Get. Enumerate, Subscribe) and Execute(Invoke) permissions in WinRM ACL for needed Windows Sever User ([Issue](https://github.com/ansible/ansible/issues/16478)):

<pre-formatted>

     PS C:\> winrm configSDDL default

</pre-formatted>

#### `Post-Troubleshooting`
Manually replay initial script on Ansible Control Machine:

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>