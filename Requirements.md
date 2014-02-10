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

EOP provides for different installation scenarios and this page describes the hardware and software requirements for EOP in each of these scenarios.


#### Contents:

1. [Hardware Requirements](#Hardware_Requirements)
2. [Software Requirements](#Software_Requirements)
3. [Supported Operating Systems](#Supported_Operating_Systems)


### 1. <a name="Hardware Requirements"></a>Hardware Requirements

With EOP two different installations are possible depending on the hardware installed on your computer and the options chosen during the installation process. The first one (i.e. basic installation) is for machines with 4GB of RAM, whereas the second one (i.e. advanced installation) requires at least 5GB of RAM.
Please note that running BIUTEE EDA requires the advanced installation as described in the [Step by Step Tutorial](https://github.com/hltfbk/Excitement-Open-Platform/wiki/Step-by-Step-Tutorial).


### 2. <a name="Software_Requirements"></a>Software Requirements

EOP contains several components for preprocessing data and for annotating textual entailment relations. Components for pre-processing for example allow for annotating data with useful information (e.g. lemma, part-of-speech) whereas textual entailment components allow for training new models and then using them to annotate entailment relations in new data. With EOP each of these facilities is accessible both via Application Program Interface (![api][api_image]) and Command Line Interface (![cli][cli_image]) and this involves additional software to be installed, i.e.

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

The software above can be obtained either from their web sites or, when Ubuntu is used, by Ubuntu Software Center that is a high-level graphical front end for the APT/dpkg package management system.


### 3. <a name="Supported_Operating_Systems"></a>Supported Operating Systems

The platform has been tested on Ubuntu (12.04) LTS 64 bits. However, it might be possible to port it to other operating systems given that most of the code is written in Java.

