## Installation

There are several ways to install and run Ganga:

#### CVMFS

If you have access to CVMFS, Ganga can be found at `/cvmfs/ganga.cern.ch/`. This will be kept up-to-date with the latest release that you can run directly with:

`/cvmfs/ganga.cern.ch/ganga`

#### PyPI Install

[In Progress]

#### Ganga Install Script

There is an install script provided [here](http://ganga.web.cern.ch/ganga/download/ganga-install) that will not only download and install Ganga but also all the externals required as well. To run it, download it and do the following:

`python ganga-install --extern=GangaDirac <RELEASE>`

#### From Github

You can always download a `.zip/.tar.gz` of a release from github [here](https://github.com/ganga-devs/ganga/releases). Simply unzip the file where you want Ganga to be available and then you can run it using:

`<install-dir>/ganga-<RELEASE>/bin/ganga`

Note that this will not install any of the additional packages Ganga requires so you may have import errors when running. If so, please install the appropriate python packages on your system.

## First Steps

