# This page is under review

Differently to other git workflows, like the centralized workflow, in the adopted forking workflow when new developers want to start working on the project, they do not clone the official repository but create a personal copy of that repository by forking it. In this way they have a server-side copy, whereas to have a copy of the repository on their local machine they have to clone the repository (i.e. this is simply done by the git clone command). 

![Forking-Workflow](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/forking-workflow-50p.jpg)

The fork is called _origin_ (that it because it is the origin of your local development repository) whereas the canonical project repository is called _upstream_ (because it is upstream from _origin_).
The developers work on their local copy of the software and then push their local commits to origin to update their own repository on GitHub with the changes. Finally, they do a pull request to let the maintainer of the platform know that a contribution is ready to be integrated. In turn, the maintainer checks the update to be sure that the changes do not break the project and merge it into the master branch.


### Forking the EOP project  

Forking the project is required to take a copy of the project’s source code for independent development. To do that the first step consists in logging in to your personal Github account and then fork the repository project by clicking the Fork button at the top of the EOP github page (i.e. https://github.com/hltfbk/Excitement-Open-Platform). GitHub creates a public clone of the project in your GitHub account, e.g. https://github.com:user_account/Excitement-Open-Platform.git


### Cloning your fork

After forking the project, you need to clone it. By the following instructions you will make a copy of your fork and download the code on your local computer:
```
1. mkdir excitement_open_platform-git
2. cd excitement_open_platform-git
3. git clone git@github.com:user_account/Excitement-Open-Platform.git
```

where user_account is developer's user name on GitHub.


### Configuring remotes  
When a repository is cloned, it has a default remote called origin that points to your fork on GitHub, not the original repository it was forked from. To keep track of the original repository, you need to add another remote named upstream:
```
git remote add upstream git@github.com:hltfbk/Excitement-Open-Platform.git
```

### Getting changes and merging  
If the original repository you forked your project from gets updated, you can add updates to your fork by the following code:
```
1. git fetch upstream (Getting changes from the original repo)
2. git merge upstream/master (Merges changes fetched into your working files)
```

### Pushing commits to your remote repository stored on GitHub:
```
git push origin master
```

### Contributing to the project  
When you want to contribute to the original fork (i.e. EOP repository), you have to send to the administrators a pull request (click on the Pull request button available from the GitHub web page).



### <a name="Getting_the_resources_and_the_configuration_files"></a>Configuration Files, Models and Resources  
Resources like WordNet and Wikipedia as well as the configuration files of the platform, the pre-trained models created by training the platform on the data sets and the data sets themselves are distributed in a separate archive file. The archive contains internal/external libraries and resources whose licence is compatible with [[General Public License (GPL) version 3 | http://www.gnu.org/licenses/gpl.html]]. Libraries and resources with GPL 3.0 incompatible licenses have to be downloaded and installed separately from their own web sites. The file containing the resources can be downloaded from:

```
http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/
eop-resources/{_version_}.tar/eop-resources-{version}.tar.gz
```

where _version_ is the EOP release version the resources file is referring to. For example this is the link to download the EOP resources file in case EOP release 1.1.0 is used:  

```
http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/
eop-resources/1.1.0.tar/eop-resources-1.1.0.tar.gz
```

A specific EOP distribution should always be used with a correspondent version of the file of the resources. For example if EOP release **1.1.0** is installed, eop-resources-**1.1.0**.tar.gz has to be used with. Using a combination of different version for EOP and the file of the resources could produce errors or unexpected results.











### <a name="Code_Administration_Policy"></a> Code Administration Policy

This section holds project code administration policy of EXCITEMENT open platform: things like what are accepted as contributions, and where the contributions should be included, and with whom you should contact for adding/improving codes. 

#### Administrators 
Administrators are the people who have the right to merge code contributions back to EOP upstream. Currently, there are five EOP administrators. Here's the list and their main role for the first release. 

- Asher Stern (Bar Ilan University, BIUTEE EDA and related codes) 
- Roberto Zanoli (FBK, EDITS EDA and EOP development environment (Mvn, GitHub, etc)) 
- Rui Wang (DFKI, TIE EDA and German TE) 
- Tae-Gil Noh (Heidelberg University, German resources, LAP and UIMA type system)
- Amir H. Moin (DFKI, distribution release management)

If you are a developer who belongs to one of the institutions, the person of your institute is your administrator. If you are an external developer (who does not belong to one of the above four institutes), please contact the administrator based on the topics of the administrators.  

Note that administrators are responsible for the following two issues. 
+ Appropriateness of the contribution: For example, the new code is well located in CLC, etc  
+ Quality of the contribution: The code follows the coding standard and component policy of EXCITEMENT, as defined in the specification.  

It is recommended that a developer should contact the administrator before starting the actual development of a new code module. By doing so, the appropriateness of the contribution can be checked with the intention and goal of the contribution, even before the actual development. 

#### Project Layout 
One project (maven module) for each EDA: As a default, we keep each EDA as independent module that depends on CLC. When the number of classes for a specific EDA is too small (less than 5), we can put it in the core.

#### What kind of code can be part of EXCITEMENT open platform? 
Excitement Open Platform has a clear goal policy on inclusion of a code in the EOP project space. EOP project will include codes that implement the EXCITEMENT open specification: codes that are directly and indirectly used by components that implements EXCITEMENT specification. This means that generic NLP tools, as long as they are not related/used by a component, should not be included in the platform. 
Practically, consult one of the Administrators and ask him/her about adding a module/component in EOP. 


#### Improving existing codes: To whom should I discuss?  
- If you are improving something in CLC: coordinate this with one of the administrator. If the issue is not simple, the administrator will discuss the issue with other administrators, to make a concrete decision. 
- If you are improving something not in CLC, but in a module provided by EOP code base: you have to discuss this with the module owner. Each of the module has one or more owners, basically noted in the JavaDoc. Module owners can decline your propose. If module owner is unclear, simply contact one of the administrators. 

In both cases, contacting an administrator as soon as possible and declare your intention and goal is a sound idea. This will make things much clearer for your contribution to be included in EOP. 

#### Issue of License 
- Note that the Excitement Open Platform has "dual license" policy. Its main license is GPL v3, but all EOP contributions (codes that are stored in EXCITEMENT GitHub) can be released as LGPL. This dual license policy is to support industrial use cases where EOP has to be used with proprietary licensed code modules. 
- Each and every developer must accept this dual license policy. See [AcceptingLicensePolicy], for the information how you can express your acceptance. This must be done before merging any new contribution back to EOP. 
- If you code uses 3rd-party codes, please make sure you code is not breaking the license compatibility. (For example, linking a proprietary library in main release (GPL v3), can be done on your computer, but such code cannot be re-distributed to EOP main upstream). See [Platform license] for more detail. 
