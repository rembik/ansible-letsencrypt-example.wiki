**`Pre-Setup`**

* Make sure all Windows servers are pre-configured for remote management with Ansible ( [Docs](http://docs.ansible.com/ansible/intro_windows.html#windows-how-does-it-work)).

* Make sure to set right Policy [Restricted PowerShell Execution Policies](http://go.microsoft.com/fwlink/?LinkID=135170) when executing PowerShell 
update-certificate scripts on Windows servers:

<pre-formatted>

    PS C:\> Set-ExecutionPolicy RemoteSigned -force

</pre-formatted>

* Make sure to set Read(Get. Enumerate, Subscribe) and Execute(Invoke) permissions in WinRM ACL for needed Windows Sever User ([Issue](https://github.com/ansible/ansible/issues/16478)):

<pre-formatted>

     PS C:\> winrm configSDDL default

</pre-formatted>

**`Setup/Certificate Process`**
<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t setup,certificate

</pre-formatted>

**`Deploy Process`**

<pre-formatted>

    $ sudo ansible-playbook letsencrypt.yml --vault-password-file .vault -t deploy

</pre-formatted>