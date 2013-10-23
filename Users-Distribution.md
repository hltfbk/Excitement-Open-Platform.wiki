We provide different distributions for users depending on the fact that they want to download a zip file containing the whole source code (i.e. Downloading the EOP Source Code), they want to download the source code directly from the GitHub repository by using git (i.e. Cloning the code in the GitHub repository) or they want to use the maven artifacts as a dependency in their projects (i.e. Downloading the maven artifacts)

### Downloading the EOP Source Code
Take a look to the available releases (i.e. https://github.com/hltfbk/Excitement-Open-Platform/releases). 
and when you have decided the one you are interested in click on its version number (in bold). From the new web page click on the Source code (zip) button if you would like to download the zip file of the code or on the Source code (tar.gz) one in case you want to download the tarball file. 

### Cloning the code in the GitHub repository
Also in this case it is possible to have a list of the available releases form https://github.com/hltfbk/Excitement-Open-Platform/releases but in contrast to the previous option we will use git to create our local copy of the EOP code starting from the code in GitHub. To do that we assume that git (http://git-scm.com/) has been already installed on your machine.

The following procedure lists the steps you would need to do supposing you are interested in v1.0.2 of EOP:

1. mkdir excitement_open_platform-git (creating a directory called excitement_open_platform-git)
2. cd excitement_open_platform-git (going into the directory)
3. git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v1.0.2 (creating your local copy of the code)

In point 3 simply changing the release version (i.e. v1.0.2) it is possible to accede to the other versions of EOP.

## Downloading the maven artifacts
[[Using the Maven artifacts of the EOP | https://github.com/hltfbk/Excitement-Open-Platform/wiki/Detailed-manual-for-novice-users#download-the-maven-artifacts-of-the-eop]]
