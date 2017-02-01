
# Accounts at CERN for Ganga

There are VMs at CERN for:

 1. The gangamon monitoring collector @ CERN
 2. The Jenkins server and worker nodes @ CERN

These machines are named:

* gangamon-01.cern.ch  # Monitoring webserver

* ganga-ci.cern.ch  # Jenkins web frontend

* ganga-ci-worker-01.cern.ch  # Jenkins worker machine

* ganga-ci-worker-02.cern.ch

* ganga-ci-worker-03.cern.ch

* ganga-ci-worker-04.cern.ch

* ganga-ci-worker-05.cern.ch

These VM are all managed under the `IT Ganga Jenkins` group.
[openstack.cern.ch](openstack.cern.ch)

Additionally the database for the gangamon service is managed by central IT at:
[https://dbondemand.web.cern.ch/DBOnDemand/](https://dbondemand.web.cern.ch/DBOnDemand/)
(this relieves a _lot_ of the difficulties in running this service).


You will need to add yourself as a member of these group if you wish to manage these VM.

[https://e-groups.cern.ch/e-groups/Egroup.do?egroupName=ganga-jenkins-admin](https://e-groups.cern.ch/e-groups/Egroup.do?egroupName=ganga-jenkins-admin)
[https://e-groups.cern.ch/e-groups/Egroup.do?egroupName=gangamon-db](https://e-groups.cern.ch/e-groups/Egroup.do?egroupName=gangamon-db)


## Important Links

### CERN openstack

Instances of machines are managed from:

[openstack.cern.ch](openstack.cern.ch)

This is used for deploying new VM, forcing a reboot of VM or for managing the amount of resources available to a VM.

Once deployed the software running on a VM is managed via Puppet and Foreman at CERN.

### CERN Foreman

[judy.cern.ch](judy.cern.ch)

This is only accessible from CERN so the best solution I can recommend is to open a remote desktop to this machine.

## Working on the VM instances

### First access aiadm:

First login using a remote desktop to CERN (this is very heavyweight but CERN policy regarding access to additional resources is somewhat restrictive and this is the easiest solution).
https://espace.cern.ch/winservices-help/Terminal%20Services/Introduction/Pages/Win%20client.aspx
(Remember username is user@cern.ch and your cern password)
Login to cernts.cern.ch

Using putty (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) (This should be installed by default)

You now need to ssh into 'aiadm.cern.ch'. This can be done using your credentials but requires you be at the host cernts.cern.ch which you can't natively SSH into.

A useful guide on how to do most tasks with this setup is here [https://configdocs.web.cern.ch/configdocs/](https://configdocs.web.cern.ch/configdocs/)

From here you have access to create/destory/edit the machines as well as configure any of the secrets associated with these instances.

## Puppet

The puppet configuration deployed on these various machines is present in the master branch of:

[https://gitlab.cern.ch/ai/it-puppet-hostgroup-ganga_jenkins/tree/master/code](https://gitlab.cern.ch/ai/it-puppet-hostgroup-ganga_jenkins/tree/master/code)

It can take a short while for changes here to roll-out automatically hence the root certificate which allows for accessing these machines via ssh from behind the CERN firewall.

## CERN Firewall

It's not currently documented what the procedure is for getting one of these VMs to be opened through the CERN firewall. Ulrik may be best to ask on Ganga as I believe we may need to have an LHCb person sign off @ CERN for this?


## Monitoring


## Pip install

The machine ganga-ci.cern.ch should be registered as a machine which is allowed to update the releases on pip however if another machine is (re)created then we will need this.
