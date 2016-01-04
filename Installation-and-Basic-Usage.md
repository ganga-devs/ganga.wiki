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

When starting Ganga, you are greeted with a Ganga IPython prompt that gives you access to the Ganga Public Interface (GPI)  on top of the usual IPython functionality:

`*** Welcome to Ganga ***`_
`Version: 6.1.13`
`Documentation and support: http://cern.ch/ganga`
`Type help() or help('index') for online help.`

`This is free software (GPL), and you are welcome to redistribute it`
`under certain conditions; type license() for details.`


`Ganga.Utility.Config               : INFO     reading config file /home/mws/Ganga/install/6.1.14-pre/python/GangaAtlas/Atlas.ini`
`Ganga.Utility.Config               : INFO     reading config file /home/mws/.gangarc`

`For help visit the ATLAS Distributed Analysis Help eGroup:`
  `https://groups.cern.ch/group/hn-atlas-dist-analysis-help/`

`[13:15:51]`
`Ganga In [1]: `
