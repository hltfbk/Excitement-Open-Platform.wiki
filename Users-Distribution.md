We provide different distributions for users depending on the fact that they want to get the code from the GitHub repository as a zip file **Getting the zip file**, clone the code in the repository directly **Cloning the GitHub repository** or they want to use its maven artifacts inside their projects **Getting the maven artifacts**. Basically getting the code from the zip file or cloning the project directly are two ways to obtain the same code whereas the maven artifacts are stored in the EOP maven repository and can be downloaded by Maven as dependencies.

### Getting the zip file ###
The available releases are in https://github.com/hltfbk/Excitement-Open-Platform/releases. After deciding for one of them, the release can be downloaded by clicking on its version number (e.g. v1.0.2). Then from the web page being viewed, click on the **Source code (zip)** button if you would like to download the zip file of the code or on the **Source code (tar.gz)** button in case you want to download the tarball file. 

### Cloning the code in the GitHub repository ###
Also in this case it is possible to have a view of the available releases from https://github.com/hltfbk/Excitement-Open-Platform/releases but in contrast to the previous case you will use **git** to create our local copy of the EOP code starting from the code in GitHub. To do that we assume that git (http://git-scm.com/) has been already installed on your machine.

The following procedure lists the steps you would need to do supposing you are interested in v1.0.2 of EOP:

1. mkdir excitement_open_platform-git (creating a directory called excitement_open_platform-git)
2. cd excitement_open_platform-git (going into the directory)
3. git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v1.0.2 (creating your local copy of the code)

Simply changing the release version (i.e. v1.0.2) it is possible to accede to the other versions of EOP.

### Downloading the maven artifacts
This section is for users who wants to use EOP as a dependency of their projects. The maven artifacts are available from the releases repository in the maven artifacts repository: http://hlt-services4.fbk.eu:8080/artifactory/
