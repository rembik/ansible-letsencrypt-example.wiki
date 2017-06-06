## Pre-configuration
### proxy-/webservers
* [[Sophos UTM|configure-sophos-utm]]
* [[Windows Servers|configure-windows-server]]
* [[Spiceworks Network Monitor|configure-spiceworks-monitor]]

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

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup

</pre-formatted>

### Certificate
#### `Post-Troubleshooting`
Manually replay initial script on Ansible Control Machine:

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t certificate

</pre-formatted>

### Deployment

#### `Post-Troubleshooting`
Manually replay initial script on Ansible Control Machine:

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>