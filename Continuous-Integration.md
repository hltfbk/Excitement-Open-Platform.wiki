Continuous Integration is a software development practice where developers of a team integrate their work frequently (e.g. daily). Each integration is then checked by an automated build, to detect integration errors as quickly as possible. The main goal of continuous integration is to avoid the so called integration hell, a borderline case happening when developers commit their work all together at the end of their development. 

![Jenkins](../blob/gh-pages/wiki-images/jenkins.jpg?raw=true)

<a href="http://hlt-services4.fbk.eu:8080/artifactory/webapp/browserepo.html?9-9.ILinkListener-browseRepoPanel-nodePanelContainer-nodePanel-tabs-tabs~container-tabs-5-link">downlaods</a>  

Jenkins, the adopted continuous integration tool, monitors both the master branch in the official repository as well as the server-side copy of the developers. As a result the maintainer can check the report prepared by Jenkins for that contribute, both before merging it and after its integration in the master branch. In case of failure Jenkins notifies the maintainer and the developers’ team. To see the current state of EOP you can follow this link: <a href="http://hlt-services4.fbk.eu:8080/jenkins/" target="_blank">hlt-services4.fbk.eu:8080/jenkins/</a>  
In addition we configured Jenkins to expose the current status of the EOP build as an image in a fixed URL. Then we put this URL into the GitHub README.md page so that developers can see the current state of the build.



