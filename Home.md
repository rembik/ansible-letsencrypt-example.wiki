## Pre-configuration
### proxy-/webservers
* [[Sophos UTM|configure-sophos-utm]]

## Troubleshooting 
### Setup
#### Lexicon
`pip install pyparsing` fails when setup Lexicon:
<pre-formatted>

    $ sudo apt-get purge python-pip \
    curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py" \
    python get-pip.py \
    rm get-pip.py \
    sudo apt-get install python-pip

</pre-formatted>

Manually replay initial script on Ansible management server:
<pre-formatted>

    $ ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup,certificate

</pre-formatted>

### Deployment
#### Windows
[Restricted PowerShell Execution Policies](http://go.microsoft.com/fwlink/?LinkID=135170) when executing PowerShell 
update-certificate scripts on Windows servers:
<pre-formatted>

    PS C:\> Set-ExecutionPolicy RemoteSigned -force

</pre-formatted>
Manually replay initial script on Ansible management server:
<pre-formatted>

    $ ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>