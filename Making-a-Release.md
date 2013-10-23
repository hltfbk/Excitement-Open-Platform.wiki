As shown in the picture below, the EOP repository contains two main branches, namely master and release. The release branch is the branch containing the code that is supposed to be in a production-ready state whereas the master branch is the main branch containing the code to be incorporated into the next release. Developers commit the work done in their private forks into this branch. When the source code in the master branch reaches a stable point and is ready to be released, all of the changes have to be merged back into release and tagged with a release number. The releases are then downloaded from the EOP repository and distributed as zip files and/or maven artifacts. At the end of the procedure the created artifacts will be available from the EOP maven repository (i.e. this operation is done automatically by the maven release plugin) whereas the zip file will be available form the EOP web site.

![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/releases.jpg)

For each new distribution release, release managers should first follow the procedure mentioned below and then upgrade the EOP website as explained on this page.

Also, please note that the paths in the config files (available in the config dirctory) should be updated to the new release version.

In the rest of this section we will see how to create a new release of the code, its documentation and finally we report the policy that should be used for release numbering.



## How to create a new release of the code

This procedure allows for preparing and deploying the EOP maven artifacts in an “automatic” way (i.e. the maven plugins take care of a number of operations that otherwise should be done manually). At the end of the procedure the maven artifacts will be in the EOP internal artifactory maven repository (i.e. http://hlt-services4:8080/artifactory) whereas the version of the SNAPSHOT in the master branch will have been incremented (e.g. 0.1-SNAPSHOT will be 0.2-SNAPSHOT) and the releases in the release branch will have been tagged (e.g. v0.1) and their SNAPSHOT suffixes removed.

Before starting the procedure, the following checks need to be performed:

* Make sure the clone of the repository is update-to-date: `git clone https://github.com/hltfbk/Excitement-Open-Platform`;

* Make sure the user and password for the internal repository are in the local maven setting, i.e. `.../.m2/settings.xml`, like this:

`
<servers>
  <server>
    <username>...</username>
    <password>...</password>
    <id>hlt-services4.fbk.eu</id>
  </server>
</servers>
`

* Make sure the `JAVA_HOME` variable is probably set (maybe for Mac OS only, no need for Ubuntu).

The following steps will be firstly described and then followed by the commands need to be entered. `v0.1` is the placeholder here, which should be replaced by the real release version number (please consider the [[release numbering policy | https://github.com/hltfbk/Excitement-Open-Platform/wiki/How-do-we-make-a-new-release%3F#release-numbering-policy]]).

1. Create a tmp branch from master and switch to it: `git checkout -b tmp/v0.1 master`;

2. Change the pom (by removing the SNAPSHOT suffix), commit and tag version, re-change pom (by adding the SNAPSHOT suffix and incrementing the SNAPSHOT version and commit: `mvn release:prepare`; Note that during this step, the correct release version number and the development version number need to be entered.

3. Get the tagged version, compile and deploy: `mvn release:perform`;

4. Switch back to the master branch: `git checkout master`;

5. Merge the version back into master: `git merge --no-ff tmp/v0.1`; Note that merging the tmp branch into the master branch generating a merge commit (even if it was a fast-forward merge).

6. Switch to the release branch: `git checkout release`;

7. Merge the version back into release but the tagged version instead of the `tmp/v0.1` HEAD: `git merge --no-ff tmp/v0.1~1`; This means merging into release the commit **before** the HEAD of the branch `tmp/v0.1`.

8. Removing the tmp branch: `git branch -D tmp/v0.1`;

9. Push everything, branches and tags: `git push --all && git push --tags`.

The following figures depict the main git operations of the reported procedure:

![git_automatic_procedure_1](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/git_automatic_procedure_1.jpg?login=amirhmoin&token=3f53f700b012e91e63a319e4b72f14eb)

![git_automatic_procedure_2](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/git_automatic_procedure_2.jpg?login=amirhmoin&token=c932dc5641e0371fe1d4d45c89229452)

Furthermore, one could find the automatically generated artifacts in the FBK artifactory:
[[http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/]]

Finally, please manually create and upload the binary release (create it by `mvn package assembly:assembly`) and the eop-resources archive (note that the paths in the config files should be updated to the new release version) to the FBK artifactory, at http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/EOP-release/ and http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/, respectively, and upgrade the website as explained below. 

Also, please update the links in the user manual:

https://github.com/hltfbk/Excitement-Open-Platform/wiki/Detailed-manual-for-novice-users#download-the-eop-binary-release-no-build-required



## How to create the documentation of the new release

For each new release, after following the above mentioned procedure, the release managers should also upgrade the EOP website. To this aim, after updating the links in the src/site/site.xml file from the previous release number to the new release number and committing the file to the master and release branches, they should:

1. Switch to the release branch: "git checkout release".

2. Run "mvn clean", then "mvn package assembly:assembly", and finally "mvn site:site" to generate the website for the new release.

3. Copy the content of the target/site directory into a backup directory, then switch the branch to gh-pages (via "git checkout gh-pages") and put the content of the backup folder there in the gh-pages branch. This branch should always store the content of the EOP website which is hosted on Github.

4. Finally, push it: "git add .", then "git commit -m 'The EOP website upgraded for the new release'", and then "git push origin gh-pages"



## Release Numbering Policy 

_(K. Fogel, Producing Open Source Software: How to Run a Successful Free Software Project, 2011)_

In each new release of a software project a number of previously reported bugs are fixed and on the other hand, a number of new bugs are introduced! Furthermore, new features and configuration options might be added. The purpose of release numbering is two-fold: the numbers should unambiguously communicate the ordering of releases (i.e. by looking at any two releases’ numbers, one can know which came later), but also they should indicate as compactly as possible the degree and nature of the changes in the release.
Release numbers are groups of digits separated by dots: e.g. 5.0.1. While the dots are merely separators and not decimal points, some projects like the Linux Kernel Project have exceptionally treated them as decimals, leading to the sequence of releases like: 0.95, 0.96, ..., 0.99, 1.0, etc. However, the convention that the dots are not decimals is now firmly established and should be considered a standard. There is no limit to the number of components (digit portions containing no dots), but most projects do not go beyond three or four.

Most projects have rules about what kinds of changes are allowed into a release if one is only incrementing the micro number, different rules for the minor number, and still different ones for the major number. While there is no set standard for these rules yet, here is one policy which has been followed by a number of successful open source projects. This policy is adapted from the numbering system used by the APR project:

1. Changes to the micro number only (that is, changes within the same minor line) must be both forward- and backward-compatible. That is, the changes should be bug fixes only, or very small enhancements to existing features. New features should not be introduced in a micro release.

2. Changes to the minor number (that is, within the same major line) must be backward-compatible, but not necessarily forward-compatible. It’s normal to introduce new features in a minor release, but usually not too many new features at once.

3. Changes to the major number mark compatibility boundaries. A new major release can be forward- and backward-incompatible. A major release is expected to have new features, and may even have entire new feature sets.

Some projects like the Linux Kernel Project, use the parity of the minor number component to indicate the stability of the software: even means stable, odd means unstable. This applies only to the minor number, not the major and micro numbers. Increments in the micro number still indicate bug fixes (no new features), and increments in the major number still indicate big changes, new feature sets, etc.

In the EOP, we are also going to follow the same policies which are mentioned for the ARP and the Linux Kernel projects for our distribution release numbering.