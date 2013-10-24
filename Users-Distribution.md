We provide different distributions for users depending on the fact that they want to get the code from the GitHub repository as a zip file [Getting the zip file of the code](#Getting_the_zip_file_of_the_code), clone the code in the repository directly  [Cloning the code in the GitHub repository](#Cloning_the_code_in_the_GitHub_repository) or they want to use its maven artifacts inside their projects [Getting the maven artifacts](#Getting_the_maven_artifacts). Basically getting the code from the zip file or cloning the project directly are two ways to obtain the same code whereas the maven artifacts are stored in the EOP maven repository and can be downloaded by Maven as dependencies. Common to all of the distribution is the necessity to download an additional file containing both some resources like WordNet and Wikipedia and the configuration files needed to use the platform; this file can be downloaded form the EOP repository as described below in [Getting the resources and the configuration files](#Getting_the_resources_and_the_configuration_files).



### <a name="Getting_the_zip_file_of_the_code"></a> Getting the zip file of the code

The available releases are in https://github.com/hltfbk/Excitement-Open-Platform/releases. After deciding for one of them, the wanted release can be downloaded by clicking on its version number (e.g. v1.0.2). Then from the web page being viewed, click on the **Source code (zip)** button if you would like to download the zip file of the code or on the **Source code (tar.gz)** button in case you want to download the tarball file.



### <a name="Cloning_the_code_in_the_GitHub_repository"></a> Cloning the code in the GitHub repository

Also in this case it is possible to have a view of the available releases from https://github.com/hltfbk/Excitement-Open-Platform/releases but in contrast to the previous case you will use **git** to create our local copy of the EOP code starting from the code in GitHub. The following procedure lists the steps you would need to do supposing you are interested in v1.0.2 of EOP; in the example we assume that the git tool (http://git-scm.com/) has been already installed on your machine.

1. mkdir excitement_open_platform-git (creating a directory called excitement_open_platform-git)
2. cd excitement_open_platform-git (going into the directory)
3. git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v1.0.2 (creating your local copy of the code)

Simply changing the name of the version of the release (i.e. v1.0.2 in the example) it is possible to accede to the other versions of EOP.



### <a name="Getting_the_maven_artifacts"></a> Getting the maven artifacts

This section is for users who wants to use the EOP maven artifacts as dependencies of their projects. The maven artifacts are available from the releases repository in the EOP maven repository: http://hlt-services4.fbk.eu:8080/artifactory/.



### <a name="Getting_the_resources_and_the_configuration_files"></a> Getting the resources and the configuration files

Common to all of the distribution is the necessity to download an additional file containing both some resources like WordNet and Wikipedia and the configuration files needed to use the platform. This file can be downloaded at: http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/ and supposing to be interested in the release v1.0.2 of the platform this will be the file to be downloaded: http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/1.0.2.tar/eop-resources-1.0.2.tar.gz

