# Running Ganga Tests Using Docker-Jenkins
This document contains detailed explanation of how Docker-Jenkins works and how it could be efficiently used for running tests in Ganga. 
It also includes properties need to be checked to actually improve and stabilize Docker-Jenkins of Imperial LHCb. 

## Brief Introduction to Docker & Jenkins
### Docker
To explain Docker easily, it is one of the software container platform where a group can collaborate and work on codes.
Since there are individual containers in which software is running, we can go through various tests without using individual OS.

Important properties of Docker are image and container. First, we build an image with Dockerfile which includes installation of software, check user and directory etc and they are all necessary for running the tests. Then we run the image inside individual containers and therefore, run the tests given in Ganga.

### Jenkins
For Jenkins, it provides service for continuous integration. Also it is an open source automation server which can actually automate all sorts of tasks such as buildings, testings etc. Using some plugins provided from Jenkins, we can connect Ganga github with Jenkins by using webhook.
Jenkins web of Imperial LHCb is given as [Jenkins - Imperial LHCb](http://146.179.248.38:8080) [http://146.179.248.38:8080] based on centos and only be accessible in specified server link.

### Docker-Jenkins combined
Combinig Docker and Jenkins, we can run individual tests in different containers simultaneously with only one OS. Also command line would be simpler since all necessities are included in Dockerfile, all resulting in low-memory. Doesn't repeat the same progress by using cache. Thanks to Jenkins, these tests can be runned automatically and test results are easily shown in Ganga github.

## Jenkins webpage of Imperial LHCb
This document will further include process and explanation of Imperial LHCb Jenkins webpage.

### PR(pull request) projects
Basic starters are PR(pull request) projects shown as Ganga-PR, GangaDirac-PR, and GangaLHCb-PR.
If there is a pull request made in Ganga github, it automatically triggers above three projects in pull request branch and runs the tests.
After the tests, we can get results easily back into Ganga github. There are other ways to trigger them and do the retest.
If we write down "retest this please" on pull request comment, above three projects will be triggered again and runs the tests again. To trigger them individually, we can put a comment of "Ganga test", "LHCb test", and "LHCb test" all corresponding to each projects shown above.
But your github account name should be in 'Admin list' of Jenkins project or Organization visibility of your account in Ganga developers should be in public, not private.

Merging to develop branch is needed 1.test passes, 2. authorization 3. merging conflict

### Release projects
If all tests pass, it gives us a chance to go further ahead and actually include changes(from pull requests) into Ganga github by making a new version of release. 
Basic sequence is shown as 'Start release'→'Release test'→'Finish release'.

1. Start release
In this project, the version number is parameterized and we have to insert the new version manually at the beginning. It checks if the version has a proper format(_._._ where one-digit numbers are in blanks) and also checks if there are any same version made before. Finally it creates a branch called "release/{VERSION}" from develop branch. It includes making a new release note in release/ReleaseNotes-{VERSION} with version written in it.

2. Release test
If release started with no typical errors, it would automatically trigger 'Release test' project. 
'Release test' project is a pipeline project and it is related directly to projects called 'Ganga-Releasetest', 'GangaDirac-Releasetest', and 'GangaLHCb-Releasetest'. 
All those three runs the tests in 'release/{VERSION}' branch and we can expect all tests would be passes unless there were some changes made in 'develop' branch after PR merging.

3. Finish release
The last and most important step is to push the changes made in local develop or master branch back into remote git branches. 
This project is not automatically triggered from 'Release test', only manually.
After git push, branch 'release/{VERSION}' will be removed.