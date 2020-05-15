Ganga release process
=====================

The release process for Ganga is largely automated with some steps that require manual intervention for historical compatibility or for decisions to be made. The majority of the process is performed through the Jenkins UI.

For the purpose of this document, the version number ``7.0.1`` will be used but of course, that should be changed to whatever the correct version is.

Issues
------

Check the GitHub issue list at `<https://github.com/ganga-devs/ganga/milestones/7.0.0>`_ and make sure that there are no open issues or pull requests. Everything on that list should be either merged, closed or deferred to another release.

Start the release
-----------------

Create a branch for the release with called `release-7.0.0`. You can only release from branches whose name starts with 'release-' and ends with a legitimate version number that has not been used before. The version number in the branch name will be the version of the release. On this branch write the release notes in the ReleaseNotes template. Make sure this branch is up to date with all the latest changes.

When ready go to the Release pipeline on Jenkins, find your branch for the release in the list and click on the button to build it.

Jenkins will run the pipeline in Jenkinsfile_release.  This sets up a virtualenv and run the bash script startRelease.sh . The script will take care of updating the version number to the one of the branch name, putting the release notes in the right place and putting a new template in etc. It will also create a new tag on github for the release and attach the release notes to it and then upload the release to pypi. Finally it sets the DEV flag back and pushes the changes back to the release branch.

Finally merge the release branch into develop and the release is finished.

AFS installation
------------------------

This is important! Don't forget to release to AFS so ATLAS can use it.

To install on AFS login to the gangage account on lxplus. Run the script bin/install-from-github 7.0.0 .

Release to CMVFS
------------------------

The CVMFS repository `/cvmfs/ganga.cern.ch/` is found at `cvmfs-ganga.cern.ch`. Only CERN users that are members of the `Lxcvmfs-Ganga` can log in to this machine. You need to have a valid kerberos ticket to login to this machine - the easiest way to get this is to login via `lxplus` using the same account id as the one to be used on `cvmfs-ganga.cern.ch`. After this, you can do the following for direct manual intervention:
```
sudo -i -u cvganga
cvmfs_server transaction ganga.cern.ch
<do stuff at /cvmfs/ganga.cern.ch/>
cvmfs_server publish ganga.cern.ch
```
However, there is a cronjob (access it after `sudo`'ing to cvganga by using the command `crontab -e`) that runs the script:
```
check-new-ganga.py
```
This is run hourly and scrapes the release page of github in order to find out what the latest release is. If there is a new release it runs the `ganga-cvmfs-install.sh` script. This creates a virtual env (name given by the version number) in the correct CVMFS location using a version of python 2.7.13 supplied by LCG. It starts the virtualenv and installs ganga (including externals). It then makes a modification to `bin/ganga` to use the version of python in the user's environment. Subsequently the new CVMFS version is published and the install scripts from the new release are copied back to the home area in case of updates. The results are emailed to the project-ganga-developers mailing list.

There is also a script `ganga-cvmfs-install-dev.sh` that is run once per day that installs the latest version from the develop branch into the DEV folder.

In addition to Ganga, we also provide an installation of the Dirac client, primarily for users of the GridPP Dirac service. This doesn't need to be updated very often at all, but when it does, the following process should be followed:

Follow the instructions for installation at https://www.gridpp.ac.uk/wiki/Quick_Guide_to_Dirac . For the proxy, you will need to copy it in from elsewhere. Install in a directory that includes the version number and move the dirac_ui softlink in /cvmfs/ganga/cern.ch to point to the new installation. Edit the bashrc file inside to have 

export X509_CERT_DIR=/cvmfs/lhcb.cern.ch/etc/grid-security/certificates
export SSL_CERT_DIR=/cvmfs/lhcb.cern.ch/etc/grid-security/certificates

to point to a location that is updated all the time. Do not touch X509_VOMS_DIR.