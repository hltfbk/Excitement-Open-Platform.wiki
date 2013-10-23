We provide different distributions for users depending on the fact that they want to download a zip file containing the whole source code (i.e. Downloading the EOP Source Code), they want to download the source code directly from the GitHub repository (i.e. Cloning the code in the GitHub repository) or they want to use the maven artifacts as a dependency in their projects (i.e. Downloading the maven artifacts)

### Downloading the EOP Source Code
The available releases are in https://github.com/hltfbk/Excitement-Open-Platform/releases. After deciding for one of them, the release can be downloaded by clicking on its version number (in bold). Then from the web page being viewed, click on the **Source code (zip)** button if you would like to download the zip file of the code or on the **Source code (tar.gz)** one in case you want to download the tarball file. 

### Cloning the code in the GitHub repository
Also in this case it is possible to have a view of the available releases from https://github.com/hltfbk/Excitement-Open-Platform/releases but in contrast to the previous case you will use **git** to create our local copy of the EOP code starting from the code in GitHub. To do that we assume that git (http://git-scm.com/) has been already installed on your machine.

The following procedure lists the steps you would need to do supposing you are interested in v1.0.2 of EOP:

1. mkdir excitement_open_platform-git (creating a directory called excitement_open_platform-git)
2. cd excitement_open_platform-git (going into the directory)
3. git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v1.0.2 (creating your local copy of the code)

Simply changing the release version (i.e. v1.0.2) it is possible to accede to the other versions of EOP.

### Downloading the maven artifacts
This section is for users who wants to use EOP as a dependency of their projects. The maven artifacts are available from the releases repository in the maven artifacts repository: http://hlt-services4.fbk.eu:8080/artifactory/
