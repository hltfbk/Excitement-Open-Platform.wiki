### [under developing]

We provide different distributions for users depending on the fact that they want to get the code as a [Zip File](#Zip_Files), clone the code from the repository [Cloning the code from the GitHub repository](#Cloning_the_code_from_the_GitHub_repository) or they want to use the EOP [Maven Artifacts](#Getting_the_maven_artifacts). Basically the code in the Zip File and that obtained by cloning the project are two ways to obtain the same code whereas the maven artifacts are stored in the EOP maven repository and can be downloaded by Maven as dependencies. Common to all of the distributions is the necessity to download an additional archive file containing the resources (like WordNet and Wikipedia) and the configuration files needed to use the platform; this archive file can be downloaded from the EOP repository as described below in [Configuration Files, Models and Resources](#Getting_the_resources_and_the_configuration_files). 

Differently to users who want to use the platform as it is, people who want to contribute to the platform must use the distributions dedicated to the developers (see the Development Section available from the right menu of page: https://github.com/hltfbk/Excitement-Open-Platform/wiki/).


### <a name="Zip Files"></a>Zip File   

EOP is available as tar.gz and zip archives:

* https:&zwnj;//github.com/hltfbk/Excitement-Open-Platform/archive/v{_version_}.zip
* https:&zwnj;//github.com/hltfbk/Excitement-Open-Platform/archive/v{_version_}.tar.gz


where _version_ is the EOP release version to be downloaded. For example this is the link in case release 1.1.0 of EOP is required:  

https:&zwnj;//github.com/hltfbk/Excitement-Open-Platform/archive/v1.1.0.zip 


### <a name="Cloning_the_code_from_the_GitHub_repository"></a> Cloning the code from the GitHub repository

The following procedure lists the steps for cloning the latest release of EOP; in the example we assume that the _git_ tool is already installed on your machine.

```
1. mkdir excitement_open_platform-git
2. cd excitement_open_platform-git
3. git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v{_version_}
```

where _version_ is the EOP release version to be downloaded, e.g. 1.1.0



### <a name="Getting_the_maven_artifacts"></a>Maven Artifacts

EOP is also distributed via the EOP maven artifactory repository and the maven artifacts are located there. They include the binary code, the sources code and the javadoc jars. To use EOP in your project specify the following dependencies in the pom.xml file of your project; all transient dependencies are resolved automatically.

```
<dependencies>
  <dependency>
    <groupId>eu.excitementproject</groupId>
    <artifactId>core</artifactId>
    <version>{version}</version>
  </dependency>
</dependencies>
```

Repositories exist as a place to collect and store artifacts. Whenever a project has a dependency upon an artifact, Maven will first attempt to use a local copy of the specified artifact. If that artifact does not exist in the local repository, it will then attempt to download from a remote repository. The repository elements within a POM specify those alternate repositories to search. To use EOP this repository has to be put in the pom.xml file of your project to:

```
<repositories>
  <repository>
    <id>FBK</id>
    <url>http://hlt-services4.fbk.eu:8080/artifactory/repo</url>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </repository>
</repositories>
```



### <a name="Getting_the_resources_and_the_configuration_files"></a> Configuration Files, Models and Resources
Resources like WordNet and Wikipedia as well as the configuration files of the platform, the pre-trained models created by training the platform on the data sets and the data sets themselves are distributed in a separate archive file. The archive contains internal/external libraries and resources whose licence is compatible with [[General Public License (GPL) version 3 | http://www.gnu.org/licenses/gpl.html]]. Libraries and resources with GPL 3.0 incompatible licenses have to be downloaded and installed separately from their own web sites. The file containing the resources can be downloaded from:

http:&zwnj;//hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/
eop-resources/{_version_}.tar/eop-resources-{version}.tar.gz


where _version_ is the EOP release version the resources file is referring to. For example this is the link to download the EOP resources file in case EOP release 1.1.0 is used:  

http:&zwnj;//hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/
eop-resources/1.1.0.tar/eop-resources-1.1.0.tar.gz


A specific EOP distribution should always be used with a correspondent version of the file of the resources. For example if EOP release **1.1.0** is installed, eop-resources-**1.1.0**.tar.gz has to be used with. Using a combination of different version for EOP and the file of the resources could produce errors or unexpected results.

