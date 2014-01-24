### [under development]

This page describes the contribution process for the EOP Project. This process is intended for developers who already have the skills required to work on the EOP but who do not yet have full committer rights. Two are the most important aspects when one wants to contribute to the EOP development. One is more technical and is related to how to work with the EOP repository to get the code and add the contributions that can be anything from a small documentation to a new component. The second aspect is more related to the procedure one should follow to declare their intentions to contribute to the code, what issue or feature one wants to work on, his/her plan to do that and existing developers EOP who can offer advice, help them become familiar with the EOP development process.

### Contents:

1. [Administrators](#Administrators)
2. [Contribution Policy](#Contribution_Policy)
3. [Contributing to the Code](#Contributing_to_the_code)
4. [Contributing to the Documentation](#contributing_to_the_documentation)

### Administrators

Administrators are the people who have the right to merge code contributions back to EOP upstream. Currently, there are five EOP administrators. Here's the list and their main role for the first release. 

- Asher Stern (Bar Ilan University, BIUTEE EDA and related codes) 
- Roberto Zanoli (FBK, EDITS EDA and EOP development environment (Mvn, GitHub, etc)) 
- Rui Wang (DFKI, TIE EDA and German TE) 
- Tae-Gil Noh (Heidelberg University, German resources, LAP and UIMA type system)
- Amir H. Moin (DFKI, distribution release management)


#### Main Administrators Responsibilities

Administrators are responsible for the following two main issues:
* Appropriateness of the contribution: For example, the new code is well located in CLC, etc  
* Quality of the contribution: The code follows the coding standard and component policy of EXCITEMENT, as defined in the specification.  

To evaluate the quality of a contribution they should do at least:
* Check the contribution for correctness, and coding style.
* Check the report prepared by Jenkins for that contribution: Jenkins runs the junit tests, builds the code, as well as run some maven plugins (e.g. checkstyle) to evaluate the software quality. Given that Jenkins tests the developers' repositories only during the night that report couldn't be available. In that case the administrators:
  * wait for the report
  * ask the developers to build their code from now by Jenkins (it is possible by using the Jenkins functionalities available from the its web interface)
  * run that test by themselves. 


### Contribution Policy

This page focuses on the contributing side of the process.

1. Find something interesting to work on

The most obvious thing to work on is a bug or enhancement about which you are passionate. In addition a list of available projects may be found in the _Get Involved_ Section.

2. Discuss your intended change

Before you invest significant time working on a change it may be worth discussing what you're trying to do with other engineers working on the same code. They're likely to be able to offer comments and suggestions that will result in a higher-quality change and a smoother submission process. Announcing that you're working on a particular item can also help to avoid wasted effort in case someone else is already working on it.

3. Discuss your intended change

EOP is stored in a GitHub repository. GitHub offers free accounts for users and organizations working on open source projects. Creating your personal account on GitHub is one of the first thing to do when you want to contribute to EOP.

3. Submit you code

Your code must be built and tested on all relevant platforms before submission. To help the administrator developers check your code, before making a pull request, you should:

* Check for errors and warnings. Preparing junit tests for testing the code and using software environments like Eclipse IDE for development are good practices.
* We use Jenkins for continuous integration. It monitors the code in the EOP upstream as well as the developers' repositories on GitHub. Check the report prepared by Jenkins for the code on your repository. Jenkins tests the developers' repositories only during the night but it is possible to run the tests from the Jenkins web interface.

4. Work with your sponsor

If you are a developer who belongs to one of the institutions involved in the Excitement Project, the person of your institute is your sponsor. If you are an external developer (who does not belong to one of the above four institutes), please contact the administrators. If an existing EOP developer decides to sponsor your proposed work then that person will take ownership of that work. He/She will be your sponsor who evaluates your work for correctness, performance, and coding style and if all goes well, after your pull request, he/she will push your contribution into the EOP upstream.


## <a name="Contributing_to_the_code"></a> Contributing to the Code

Differently to other git workflows, like the centralized workflow, in the adopted forking workflow when new developers want to start working on the project, they do not clone the official repository but create a personal copy of that repository by forking it. In this way they have a server-side copy, whereas to have a copy of the repository on their local machine they have to clone the repository (i.e. this is simply done by the git clone command). 

![Forking-Workflow](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/forking-workflow-50p.jpg)

The fork is called _origin_ (that it because it is the origin of your local development repository) whereas the canonical project repository is called _upstream_ (because it is upstream from _origin_).
The developers work on their local copy of the software and then push their local commits to origin to update their own repository on GitHub with the changes. Finally, they do a pull request to let the maintainer of the platform know that a contribution is ready to be integrated. In turn, the maintainer checks the update to be sure that the changes do not break the project and merge it into the master branch.


### Forking the EOP project  

Forking the project is required to take a copy of the project’s source code for independent development. To do that the first step consists in logging in to your personal Github account and then fork the repository project by clicking the Fork button at the top of the EOP github page (i.e. https://github.com/hltfbk/Excitement-Open-Platform). GitHub creates a public clone of the project in your GitHub account.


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


### Pushing commits to your remote repository:

```
git push origin master
```


### Contributing to the project  

When you want to contribute to the original fork (i.e. EOP repository), you have to send to the administrators a pull request (click on the Pull request button available from the GitHub web page).


## <a name="contributing_to_the_documentation"></a> Contributing to the Documentation

To write the documentation the new GitHub wiki editor is used. It is available from the EOP GitHub repository and its main features include:

* Functional support for most popular markup languages (e.g. Markdown).
* Full-page preview.
* Revert capabilities.

![wiki_editor_2](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/wiki_editor_2.jpg)

With the wiki editor you can both create new pages (by the _New Page_ button) or edit an existing one (by the _Edit Page_ button).

![wiki_editor_1](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/wiki_editor_1.jpg)

