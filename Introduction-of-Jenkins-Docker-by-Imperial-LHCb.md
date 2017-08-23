This document contains brief introduction of Docker-Jenkins, which is useful for automated tests and continuous integration.

To explain Docker easily, it is one of the software container platform where a group can collaborate and work on codes.
Since there are individual containers in which software is running, we can go through various tests without using individual OS.

Important properties of Docker are image and container. First, we build an image with Dockerfile which includes installation of software, check user and directory etc and they are all necessary for running the tests. Then we run the image inside individual containers and therefore, run the tests given in Ganga.

For Jenkins, it provides service for continuous integration. Also it is an open source automation server which can actually automate all sorts of tasks such as buildings, testings etc. Using some plugins provided from Jenkins, we can connect Ganga github with Jenkins by using webhook.
Jenkins web of Imperial LHCb is given as 146.179.248.38:8080 based on centos and only be accessible in specified server link.

Combinig Docker and Jenkins, we can run individual tests in different containers simultaneously with only one OS. Also command line would be simpler since all necessities are included in Dockerfile, all resulting in low-memory. Doesn't repeat the same progress by using cache. Thanks to Jenkins, these tests can be runned automatically and test results are easily shown in Ganga github.


This document will include more explanation of Imperial LHCb Jenkins web.
Basic starters are PR(pull request) projects shown as Ganga-PR, GangaDirac-PR, and GangaLHCb-PR.
If there is a pull request in Ganga github, it automatically triggers above three projects in pull request branch. Therefore images are built from Dockerfiles and tests are runned in individual containers.
After the tests, we can actually notice results easily in Ganga github. There are other ways to trigger them and do the retest. If we write down "retest this please", above three projects will be triggered again and runs the tests again. To trigger them individually, we can put a comment of "Ganga test", "LHCb test", and "LHCb test" all corresponding to each projects shown above.
