### [under reviewing - Alberto]

<!---
These links are available anywhere in the document
--> 
[api_image]: ../blob/gh-pages/wiki-images/step-by-step-tutorial/api_image2.jpg?raw=true
[cli_image]: ../blob/gh-pages/wiki-images/step-by-step-tutorial/cli_image.jpg?raw=true
[java]: http://www.oracle.com/technetwork/java/javase/downloads/index.html
[maven]: http://apache.mirror.digionline.de/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz
[git]: http://git-scm.com/
[eclipse]: http://www.eclipse.org/juno/
[ant]: http://ant.apache.org/
[treetagger]: http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/
<!---
End
--> 

EOP contains several components for preprocessing data and for annotating textual entailment relations. Components for pre-processing for example allow for annotating data with useful information (e.g. lemma, part-of-speech) whereas textual entailment components allow for training new models end then using them to annotate entailment relations in new data. Each of these facilities is accessible both via Application Program Interface (api) and Command Line Interface (cli). Then with EOP two different installations are possible depending on the hardware installed on your computer and the options chosen during the installation process. The first one (i.e. basic installation) is for machines with 4GB of RAM, whereas the second one (i.e. advanced installation) requires at least 5GB of RAM.


| | ![cli][cli_image] | ![api][api_image] |
|:---------:|:----------:|:----------:|
| [Java Development Kit (JDK) 1.7][java] | YES | YES |
| [Apache Maven 3.0.x][maven]  | YES | NO |
| [Eclipse + m2e Maven plugin (Juno or later)][eclipse] | NO | YES |
| [ant][ant](1) | YES | YES |
| [treetagger][treetagger](1) | YES | YES |
| [git][git](2) | |

(1) optional
(2) for developers only


### Contents:

1. [Hardware Requirements](#Hardware_Requirements)
2. [Software Requirements](#Software_Requirements)
3. [Supported Operative Systems](#Supported_Operative_Systems)



## 2. <a name="Software_Requirements"></a>Software Requirements

To use the platform the following software is supposed to be already installed:

* [[Java Development Kit (JDK) 1.7 | http://www.oracle.com/technetwork/java/javase/downloads/index.html]] (Please note that JDK 1.6 might not work).
* [[Apache Maven 3.0.x | http://apache.mirror.digionline.de/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz]] (Please note that Apache Maven 2.x might not work).
* [[git | http://git-scm.com/]] (That is for developers only or for those users who want to work with the source code hosted on GitHub instead of using the Zip File distribution.).


## 3. <a name="Supported_Operative_Systems"></a>Supported Operative Systems

The platform has been tested on Ubuntu (12.04) LTS 64 bits. However, it might be possible to port it to other operating systems given that most of the code is written in Java.

