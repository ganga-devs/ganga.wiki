# Running Ganga Tests Using Docker-Jenkins
This document contains detailed explanation of how Docker-Jenkins work and how it could be efficiently used for running tests in Ganga. 
We can also notice that there are still some improvements needed to actually stabilize Docker-Jenkins of Imperial LHCb. 

## Brief Introduction to Docker & Jenkins
### Docker
Docker is one of the software container platform where a group can collaborate and work on codes easily.
Since there are individual containers in which software is running, we can go through various tests without using individual OS.
For each set of tests, Docker itself isolates the environment and software setup. 
Important properties of Docker are image and container.
You can refer to a simple diagram shown below for understanding the process. 
First, we build an image with Dockerfile which includes installation of software, user identification, directory information, etc.

> $ Docker build [options] {image}:{tag}

Of course, they are all necessary for running the tests. 
Next, we run the image inside individual containers and the tests given in Ganga will run.

> $ Docker run [options] {image}:{tag}

![Docker image & container](http://i.imgur.com/chzCRpU.jpg)

### Jenkins
Jenkins is an open source automation server which can actually automate all sorts of tasks.
From above properties, it basically provides service for continuous integration and release management.
Using some plugins given in Jenkins, we can connect Ganga github with Jenkins by using webhook.
Jenkins webpage of Imperial LHCb is given as [Jenkins - Imperial LHCb](http://146.179.248.38:8080) [http://146.179.248.38:8080] based on centos and only be accessible in specified server link.
Thanks to Jenkins, Ganga tests can be runned automatically and test results are easily shown in Ganga github.
You can write command lines in Jenkins configuration to make a project work in a specified way.

## Jenkins webpage of Imperial LHCb
This document further includes process and explanation of Imperial LHCb Jenkins webpage.

### 1. PR(pull request) projects
Basic starters are PR(pull request) projects shown as Ganga-PR, GangaDirac-PR, and GangaLHCb-PR.
If there is a pull request made in Ganga github, it automatically triggers above three projects in pull request branch and runs the tests.
After the tests, we can get results easily back into Ganga github PR like example below. 
![Tests results in Ganga github PR](http://i.imgur.com/eOXzVOK.jpg)
For more detailed information of tests results, you can click 'Details' on the right of tests and it will guide you to Jenkins or Travis.
Also there are other ways to trigger them and do the retest.
If we write down "retest this please" on pull request comment, above three projects will be triggered and runs the tests again. To trigger them individually, we can put a comment of "Ganga test", "Dirac test", and "LHCb test" all corresponding to each projects shown above.
But your github account name should be in 'Admin list' of Jenkins project to do the retest. Else, organization visibility of your account in Ganga developers should be in public, not private. After the tests, we also need authorization from other people in Ganga Developers. If there are no merging conflicts, we can finally merge the pull request branch into 'develop'.

For GangaDirac and GangaLHCb, authorization or credential problems are more complicated. Therefore, we decided to show Jenkins configuration for both below.

1. GangaDirac-PR
> docker build -t ganga-dirac-pr:$BUILD_NUMBER -f python/GangaDirac/test/Dockerfile .
> docker run --name GangaDiracPR_$BUILD_NUMBER -e vo='gridpp' -v /var/lib/jenkins/.globus:/home/ganga/.globus ganga-dirac-pr:$BUILD_NUMBER || true
> docker cp GangaDiracPR_$BUILD_NUMBER:/home/ganga/tests.xml $WORKSPACE
> docker cp GangaDiracPR_$BUILD_NUMBER:/home/ganga/coverage.xml $WORKSPACE

2. GangaLHCb-PR
> docker build -t ganga-lhcb-pr:$BUILD_NUMBER -f python/GangaLHCb/test/Dockerfile .
> docker run --privileged --name GangaLHCbPR_$BUILD_NUMBER -v /var/lib/jenkins/.globus:/root/.globus ganga-lhcb-pr:$BUILD_NUMBER || true
> docker cp GangaLHCbPR_$BUILD_NUMBER:/root/ganga/tests.xml $WORKSPACE
> docker cp GangaLHCbPR_$BUILD_NUMBER:/root/ganga/coverage.xml $WORKSPACE

Finally, basic diagram of how PR works with two independent PRs is located below.
![PR diagram](http://i.imgur.com/tyUzdI5.jpg)

### 2. Release projects
If all tests pass, it gives us a chance to go further ahead and actually include changes(from pull requests) into Ganga github by making a new version of release. 
Basic sequence is shown as 'Start release'→'Release test'→'Finish release'. Since we are still working on Release process, we made all branches name to be '-test' tagged behind like 'develop-test', 'master-test', and 'release-test'. Therefore, we can avoid having troubles with actual branches. 'develop-test' and 'master-test' branches are deleted for now but you can easily make one by copying original 'develop' and 'master' branches.

1) Start release

In this project, version number is parameterized and we have to insert a new version manually at the beginning. It checks if the version has a proper format(three one-digit numbers with a dot between them. For example, 6.7.1) and also checks if there are any same version made before. Finally it creates a branch called 'release-test/{VERSION}' from 'develop-test' branch. It includes making a new release note in directory release-test/ReleaseNotes-{VERSION} with version written in it.

2) Release test

If release started with no typical errors, it would automatically trigger 'Release test'.
'Release test' is a pipeline project and it is connected directly to projects called 'Ganga-Releasetest', 'GangaDirac-Releasetest', and 'GangaLHCb-Releasetest'. 
All those three run the tests in 'release-test/{VERSION}' branch and we can expect all tests would pass unless there were some changes made in 'develop-test' branch after PR merging.

3) Finish release

The last and most important step is merging 'release-test/{VERSION}' to 'develop-test' and 'master-test' branch and pushing them back into remote git branches. 
This project is not automatically triggered from 'Release test', and can only be started manually in Jenkins.
After git push, branch 'release-test/{VERSION}' will be removed.

A diagram of basic release process is shown below. In the diagram, I specified all branches without '-test'.
![Release](http://i.imgur.com/2lOoDqT.jpg)

## Some problems and improvements needed in Docker-Jenkins of Imperial LHCb
In this section, I briefly wrote problems to be solved and some improvements needed in Docker-Jenkins of Imperial LHCb

### Errors and Failures of tests

- 5 failures and some skips of tests in GangaDirac
- sometimes a lag or some errors in GangaLHCb during tests (tests skips also happen in CERN Jenkins)
- GangaLHCb tests sometimes get totally stuck and impossible to cancel. Only way to solve this problem is to reboot Jenkins.

### Improvements

- Many changes simultaneously in pull requests will trigger PR a lot and builds of identical projects will be stacked up in queue. It would be neat if there is a way to block needless stack ups if there is a identical building going on due to PR.
- Images should be left after building since we can use cache property and reduce building time. However, there would be a lot of images in Docker and it would take over a lot of memory. We can remove all images in Docker using Cron job on a given condition (maybe once a week).
- Currently we are focusing on unit tests only. We can run other tests such as GPI later.