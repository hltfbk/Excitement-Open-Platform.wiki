We provide different distributions for users depending on the fact that they want to get the code as a zip file [Downloading the code](#Downloading_the_code), cloning the code from the repository [Cloning the code from the GitHub repository](#Cloning_the_code_from_the_GitHub_repository) or they want to use its maven artifacts inside their projects [Getting the maven artifacts](#Getting_the_maven_artifacts). Basically getting the code from the zip file or cloning the project directly are two ways to obtain the same code whereas the maven artifacts are stored in the EOP maven repository and can be downloaded by Maven as dependencies. Common to all of the distribution is the necessity to download an additional file containing both some resources like WordNet and Wikipedia and the configuration files needed to use the platform; this file can be downloaded form the EOP repository as described below in [Getting the resources and the configuration files](#Getting_the_resources_and_the_configuration_files).



### <a name="Downloading_the_code"></a> Downloading the code

**Last Offical Release**:  
[[Excitement-Open-Platform-1.0.2.zip | https://github.com/hltfbk/Excitement-Open-Platform/releases/tag/v1.0.2.zip]]  
[[Excitement-Open-Platform-1.0.2.tar.gz | https://github.com/hltfbk/Excitement-Open-Platform/releases/tag/v1.0.2.tar.gz]]  

**Previous Release**:  



### <a name="Cloning_the_code_from_the_GitHub_repository"></a> Cloning the code from the GitHub repository

The following procedure lists the steps you would need to do supposing you are interested in v1.0.2 of EOP; in the example we assume that the git tool (http://git-scm.com/) has been already installed on your machine.

1. mkdir excitement_open_platform-git (creating a directory called excitement_open_platform-git)
2. cd excitement_open_platform-git (going into the directory)
3. git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v1.0.2 (creating your local copy of the code)

Simply changing the name of the version of the release (i.e. v1.0.2 in the example) it is possible to accede to the other versions of EOP.



### <a name="Getting_the_maven_artifacts"></a> Getting the maven artifacts

This section is for users who wants to use the EOP maven artifacts as dependencies of their projects. The maven artifacts are available from the releases repository in the EOP maven repository: http://hlt-services4.fbk.eu:8080/artifactory/.



### <a name="Getting_the_resources_and_the_configuration_files"></a> Getting the resources and the configuration files

Common to all of the distribution is the necessity to download an additional file containing both some resources like WordNet and Wikipedia and the configuration files needed to use the platform. This file can be downloaded at: http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/ and supposing to be interested in the release v1.0.2 of the platform this will be the file to be downloaded: http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/1.0.2.tar/eop-resources-1.0.2.tar.gz

