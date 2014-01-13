### <a name="Getting_the_source_code_and_committing_the_contributions"></a> Source Code and Contributions

The following are the steps that developers have to follow to gives their contribution. A prerequisite for this is to have your GitHub account and local git set up previously.


1. Forking the Excitement Open Platform repository  
From the following EOP web page click the fork button. It will create a copy (your own copy) of the EOP repository in GitHub.
```
https://github.com/hltfbk/Excitement-Open-Platform
```


2. Cloning your fork  
By the following instructions you will make a copy of your fork and download the code on your local computer.
```
1. mkdir excitement_open_platform-git
2. cd excitement_open_platform-git
3. git clone git@github.com:user_name/Excitement-Open-Platform.git
```

where user_name is developer's user name on GitHub.


3. Configuring remotes  
When a repository is cloned, it has a default remote called origin that points to your fork on GitHub, not the original repository it was forked from. To keep track of the original repository, you need to add another remote named upstream:
```
git remote add upstream git@github.com:hltfbk/Excitement-Open-Platform.git
```


4. Getting changes and merging  
If the original repository you forked your project from gets updated, you can add updates to your fork by the following code:
```
1. git fetch upstream (Getting changes from the original repo)
2. git merge upstream/master (Merges changes fetched into your working files)
```


5. Pushing commits to your remote repository stored on GitHub:
```
git push origin master
```


6. Contributing to the project  
When you want to contribute to the original fork (i.e. EOP repository), you have to send to the administrators a pull request (click on the Pull request button available from the GitHub web page).



### <a name="Getting_the_resources_and_the_configuration_files"></a>Configuration Files, Models and Resources

Resources like WordNet and Wikipedia as well as the configuration files of the platform, the pre-trained models created training the platform on the data sets and the data sets themselves are distributed in a separated archive file that can be downloaded from:

```
http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/
eop-resources/{_version_}.tar/eop-resources-{version}.tar.gz
```

where _version_ is the EOP release version to be downloaded. For example this is the link to download the EOP resources file of EOP release 1.1.0:  

```
http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/
eop-resources/1.1.0.tar/eop-resources-1.1.0.tar.gz
```

This archive contains internal/external libraries and resources whose licence is compatible with [[General Public License (GPL) version 3 | http://www.gnu.org/licenses/gpl.html]]. In contrast other libraries and resources with licences that are not compatible with this one have to be downloaded and installed separately from their own web site.  