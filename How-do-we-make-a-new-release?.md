# Introdution
As shown in the picture below, the EOP repository contains two main branches, namely master and release. The release branch is the branch containing the code that is supposed to be in a production-ready state whereas the master branch is the main branch containing the code to be incorporated into the next release. Developers commit the work done in their private forks into this branch. When the source code in the master branch reaches a stable point and is ready to be released, all of the changes have to be merged back into release and tagged with a release number. The releases are then downloaded from the EOP repository and distributed as zip files and/or maven artifacts. At the end of the procedure the created artifacts will be available from the EOP maven repository (i.e. this operation is done automatically by the maven release plugin) whereas the zip file will be available form the EOP web site.

![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform-Distribution/gh-pages/wiki-images/EOP_Repository.jpg?login=amirhmoin&token=4f88de5aad351a42e2faee9081705f46)

WP8.3 is documenting the procedure of making a new release on this page in order to:

1. Ease the creation of future EOP releases.

2. See how far one could automate this process.

# The Manual/Semi-Automated Procedure

1. Download the latest source code from the [[WP4's EOP repository | https://github.com/hltfbk/Excitement-Open-Platform]]. If you are not familiar with the Git revision control system, here is the manual:
https://www.kernel.org/pub/software/scm/git/docs/user-manual.html

2. Remove the suffix SNAPSHOT and increment the version. Both of these tasks are easily doable using the Maven release plugin. If you are not familiar with that, here is the documentation:
http://maven.apache.org/maven-release/maven-release-plugin/

3. Make an annotated tag for that release in the EOP distribution repository. If you do not know how to do it, please refer to this guide on Github: http://learn.github.com/p/tagging.html

4. Build the EOP using Maven, e.g. by this command:
mvn package assembly:assembly

5. Generate the Javadoc.jar and the Sources.jar files for each of the EOP modules and for the entire EOP using the Maven Javadoc plugin and the Maven Source plugin. Here are the corresponding Maven commands:
mvn javadoc:aggregate-jar     and      mvn source:aggregate

6. Generate the EOP webiste using this command:
mvn site:site
and then commit it to branch gh-pages of the distribution repository.

7. (This step won't be done until EOP release v1.0) Manually upload these 4 artifacts for each of the EOP sub-modules and for the entire EOP to the Maven Central repository: pom, bin.jar, sources.jar, javadoc.jar
Here is the documentation for uploading the project to the Maven Central repository: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

8. Commit the above mentioned artifacts to branch release of the distribution repository, so that the EOP website visitors could download them from the website.

# The Automated Procedure
This procedure allows for preparing and deploying the EOP maven artifacts in an “automatic” way (i.e. the maven plugins take care of a number of operations that otherwise should be done manually) . At the end of the procedure the maven artifacts will be in the EOP internal artifactory maven repository (i.e. http://hlt-services4:8080/artifactory) whereas the version of the SNAPSHOT in the master branch will have been incremented (e.g. 0.1-SNAPSHOT will be 0.2-SNAPSHOT) and the releases in the release branch will have been tagged (e.g. v0.1) and their SNAPSHOT suffixes removed.

1. First create a tmp branch from master and go there:
git checkout -b tmp/v0.1 master

2. Change the pom (by removing the SNAPSHOT suffix), commit and tag version, re-change pom (by adding the SNAPSHOT suffix and incrementing the SNAPSHOT version) and commit:
mvn release:prepare 

3. Get the tagged version, compile and deploy:
mvn release:perform     

4. Get back to the master branch:
git checkout master   

5. Merge the version back into master:
git merge --no-ff tmp/v0.1. Merge the tmp branch into the master branch generating a merge commit (even if it was a fast-forward merge).

6. Go to the release branch:
git checkout release

7. Merge the version back into release but the tagged version instead of the tmp/v0.1 HEAD:
git merge --no-ff tmp/v0.1~1.
This will merge into release the commit before the HEAD of the branch tmp/v0.1.

8. Removing the tmp branch:
git branch -D tmp/v0.1        

9. Push everything, branches and tags:
git push --all && git push --tags

The following figures depict the main git operations of the reported procedure:

![git_automatic_procedure_1](https://raw.github.com/hltfbk/Excitement-Open-Platform-Distribution/gh-pages/wiki-images/git_automatic_procedure_1.jpg?login=amirhmoin&token=3f53f700b012e91e63a319e4b72f14eb)

![git_automatic_procedure_2](https://raw.github.com/hltfbk/Excitement-Open-Platform-Distribution/gh-pages/wiki-images/git_automatic_procedure_2.jpg?login=amirhmoin&token=c932dc5641e0371fe1d4d45c89229452)

# How to Generate the EOP Website

@TODO: By Amir