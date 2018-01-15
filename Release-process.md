Ganga release process
=====================

The release process for Ganga is largely automated with some steps that require manual intervention for historical compatibility or for decisions to be made. The majority of the process is performed through the Jenkins UI.

For the purpose of this document, the version number ``6.1.21`` will be used but of course, that should be changed to whatever the correct version is.

Issues
------

Check the GitHub issue list at `<https://github.com/ganga-devs/ganga/milestones/6.1.21>`_ and make sure that there are no open issues or pull requests. Everything on that list should be either merged, closed or deferred to another release.

Start the release
-----------------

Go the the `release page <https://ganga-ci.cern.ch/jenkins/view/Release/>`_ and click the "Run" button at the top of the page. This will open a window asking for the version string. Enter the desired version number ("``6.1.21``") and press "Build".

This will starts the first of the two stages of the build. It will create a release branch on GitHub called ``release/6.1.21`` and will start running the tests on that branch.

There are two Jenkins jobs associated with this step, "Start Release" and "Release Tests".

Changelog
^^^^^^^^^

Based on the GitHub closed issue list and merged PRs, update the changelog in ``release/ReleaseNotes`` within the ``releases/6.1.21`` branch.

Legacy tests
------------

Based on the `old TWiki document <https://twiki.cern.ch/twiki/bin/view/ArdaGrid/HowToReleaseProcedure>`_, log on to ``lxplus`` and make sure the proxies are available. E.g., for LHCb, run ``/afs/cern.ch/user/g/gangage/public/generate_lhcb_proxy.sh``.

Log on to the ``gangage`` account and run ``bin/test-from-github 6.1.21``. This will then ask you to run a command in each of the three experiment-specific accounts (``gangalb``, ``gangaat`` and ``gangage``). These should be run in ``screen`` sessions to help with Kerberos tokens expiring. Once all the tests have finished, run the final command given by ``test-from-github`` and it will create HTML output at `<http://ganga.web.cern.ch/ganga/release/6.1.21-pre/reports/latest/html/index.html>`_.

Manual Test (strictly optional but preferred!)
--------------
Can we please manually test the release in future. Installing it by hand and manually checking that the release branch can submit a basic Dirac job for both GridPP and LHCb Dirac would identify several bugs which have escaped testing in the past.
Also test the `pip install ganga` once the release has been finished so that we can fix anything broken in this regard sooner rather than later.

Finish release
--------------

Once we are happy with the test results, return to the Jenkins `release page <https://ganga-ci.cern.ch/jenkins/view/Release/>`_ and re-run the "Release Tests" to make sure that they've updated the GitHub status for the latest commits on the release branch. Once they're completed, press the run button in the "Finish Release box" which will re-merge the branches, make the GitHub release and upload it to PyPI.

Legacy release
--------------

The final step is to perform the legacy release actions. Log on to the ``gangage`` account again and run ``bin/install-from-github 6.1.21`` and follow the instructions there to create the LHCb manual.

Copy to AFS
-----------

Make a copy of the pre version in /afs/cern.ch/sw/ganga/install to the release version. This should already have been done in the previous step.

Release to LHCb
---------------
** No longer needed - LHCb just takes the release from /cvmfs/ganga.cern.ch/
Make a JIRA task to request the release for LHCb in the LHCbDEP (LHCb deployment) project
eg. <https://sft.its.cern.ch/jira/browse/LHCBDEP-3067>

Release to CMVFS
------------------------

The CVMFS repository `/cvmfs/ganga.cern.ch/` is found at `cvmfs-ganga.cern.ch` which can be reached through `aiadm.cern.ch`. Only CERN users that are members of the `Lxcvmfs-Ganga` can log in to this machine. After this, you can do the following for direct manual intervention:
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
This is run hourly and scrapes the release page of github in order to find out what the latest release is. If it's not available it will be installed using the old `ganga-install` script. It will also email Mark Slater (at present) to say what's happened. Due to the CVMFS machine being vanilla SL6 there is currently no way to do a simple `pip install`. However, it could be possible to clone the repo, select the correct release tag and then copy everything over to the CVMFS folder. This does mean any externals that were required would need to be updated by hand though.

In addition to Ganga, we also provide an installation of the Dirac client, primarily for users of the GridPP Dirac service. This doesn't need to be updated very often at all, but when it does, the following process should be followed:

* Create a proxy somewhere else using:
```
dirac-proxy-init -g gridpp_user
```
* `scp` this to the cvganga user area at: `/home/cvganga/proxy`
* Run the command `/home/cvganga/install-dirac.sh` to go through the installation process.
* Note that you will almost certainly want to change the version number used in this script when doing it!

