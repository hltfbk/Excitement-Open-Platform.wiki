We provide different distributions for users depending on the fact that they want to get the code as a [Compressed Archive File](#Compressed_Archive_File), clone the code from the repository [Cloning the code from the GitHub repository](#Cloning_the_code_from_the_GitHub_repository) or they want to use the EOP [Maven Artifacts](#Getting_the_maven_artifacts) (i.e. users want to use EOP as a library in their own code). Basically the code in the Compressed Archive and that obtained by cloning the project are two ways to obtain the same code whereas the maven artifacts are stored in the EOP maven repository and can be downloaded by Maven as dependencies. Common to all of the distributions is the necessity to download an additional archive file containing the resources (like WordNet and Wikipedia) and the configuration files needed to use the platform; this archive file can be downloaded from the EOP repository as described below in [Configuration Files, Models and Resources](#Getting_the_resources_and_the_configuration_files). 

Differently to users who want to use the platform as it is, people who want to contribute to the platform must use the distributions dedicated to the developers (see the Development Section available from the right menu of page: https://github.com/hltfbk/Excitement-Open-Platform/wiki/).


### <a name="Compressed Archive"></a>Compressed Archive   

EOP is available as zip and tar.gz archives:

* [[EOP v{_version_}.zip | https://github.com/hltfbk/Excitement-Open-Platform/archive/v{_version_}.zip]]
* [[EOP v{_version_}.tar.gz | https://github.com/hltfbk/Excitement-Open-Platform/archive/v{_version_}.tar.gz]]


### <a name="Cloning_the_code_from_the_GitHub_repository"></a> Cloning the code from the GitHub repository

The following procedure lists the steps for cloning the latest release of EOP; in the example we assume that the _git_ tool is already installed on your machine.

```
> mkdir excitement_open_platform-git
> cd excitement_open_platform-git
> git clone https://github.com/hltfbk/Excitement-Open-Platform/tree/v{_version_}
```


### <a name="Getting_the_maven_artifacts"></a>Maven Artifacts

EOP is also distributed via the EOP maven artifactory repository and the maven artifacts are located there. They include the binary code, the sources code and the javadoc jars. To use EOP in your project specify the following dependencies in the pom.xml file of your project; all transient dependencies are resolved automatically.

```
<dependencies>
  <dependency>
    <groupId>eu.excitementproject</groupId>
    <artifactId>core</artifactId>
    <version>{version}</version>
  </dependency>
    <dependency>
    <groupId>eu.excitementproject</groupId>
    <artifactId>lap</artifactId>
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
Resources like WordNet and Wikipedia as well as the platform Configuration Files, the pre-trained models created by training the platform on some data sets and the data sets themselves are distributed in a separate archive file. EOP can work with a number of different tools (e.g. OpenNLP) and resources. Some of them have licences that are compatible with the EOP one and so they are distributed with EOP whereas others, whose licence in not compatible, have to be downloaded and installed under the terms of their licence by users. A complete list of these tools and resources is available from the EOP Licence page while the archive containing the tools and resources that we are allowed to distribute is available from this link: [[EOP Resources Zip File v{_version_}| http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/eop-resources-{version}.tar.gz]]
