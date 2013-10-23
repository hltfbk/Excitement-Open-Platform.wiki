Differently to other git workflows, like the centralized workflow, in the adopted forking workflow when new developers want to start working on the project, they do not clone the official repository but create a personal copy of that repository by forking it. In this way they have a server-side copy, whereas to have a copy of the repository on their local machine they have to clone the repository (i.e. this is simply done by the git clone command). The developers work on their local copy of the software and then push their local commit to their own repository on GitHub. Finally, they do a pull request to let the maintainer of the platform know that a contribution is ready to be integrated. In turn, the maintainer checks the update to be sure that the changes do not break the project and merge it into the master branch.
These are the steps that a developer has to follow to gives their contribution:

Step 1: Fork the "Excitement Open Platform" repository; that will create a copy (your own copy) of the EOP repository. From the EOP web page: https://github.com/hltfbk/Excitement-Open-Platform, click the fork button.

Step 2: Clone your fork (i.e. making a copy of your fork and downloading the code)
   <ul>
     <li> mkdir excitement_open_platform-git </li>
     <li> cd excitement_open_platform-git </li>
     <li> git clone git@github.com:user_name/Excitement-Open-Platform.git </li>
   </ul>

where user_name is developer's user name on GitHub.

Step 3: Configure remotes (When a repository is cloned, it has a default remote called origin that points to your fork on GitHub, not the original repository it was forked from. To keep track of the original repository, you need to add another remote named upstream):
   <ul>
     <li> git remote add upstream git@github.com:hltfbk/Excitement-Open-Platform.git </li>
   </ul>

Step 4: If the original repository you forked your project from gets updated, you can add updates to your fork by the following code:
   <ul>
     <li> git fetch upstream (Getting changes from the original repo) </li>
     <li> git merge upstream/master (Merges changes fetched into your working files) </li>
   </ul>

Step 5: Pushes commits to your remote repository stored on GitHub:
   <ul>
     <li> git push origin master </li>
   </ul>

Step 6: When you want to contribute to the original fork (i.e. EOP repository), you have to send to the administrators a pull request (click on the Pull request button available from the GitHub web page).
