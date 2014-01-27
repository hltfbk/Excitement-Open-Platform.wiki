### [to be reviewed]

The EOP source code is hosted on [[Github | https://github.com/hltfbk/Excitement-Open-Platform]] and managed using Git. The EOP GitHub repository consists of three main branches: the release branch is the branch containing the code that is supposed to be in a production-ready state whereas the master branch is the main branch containing the code to be incorporated into the next release. The gh-pages branch contains the EOP web site.

![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/repository.jpg)

When the source code in the master branch reaches a stable point and is ready to be released, all of the changes are merged back into release. 

To quickly patch production releases EOP uses a dedicated branch namely maintenance branch. This branch is forked directly off of release. As soon as the fix is complete, it is merged into both release and master, and release is then tagged with an updated version number. The following picture show such a branch:

![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/maintenance.jpg)