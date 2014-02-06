### [under development]

<!---
These links are available anywhere in the document
--> 
[api_image]: https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/api_image2.jpg
[cli_image]: https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/cli_image.jpg
<!---
End
--> 

This guide explains how to set up and use EOP. It offers step-by-step instructions to download, install, configure, and run EOP code and its related support resources and tools. It has been thought for users who want to use the software platform as it is whereas developers who want to contribute to the code have to follow the instruction reported in the developers distribution page accessible from the menu bar on the right.   

The EOP library contains several components for preprocessing data and for annotating textual entailment relations. Components for pre-processing allow for annotating data with useful information (e.g. lemma, part-of-speech) whereas textual entailment components allow for training new models end then using them to annotate entailment relations in new data. Each of these facilities is accessible via the EOP Application Program Interface (![api][api_image]). In addition, a Command Line Interface (![cli][cli_image]) is provided for convenience of experiments and training. 

In the rest of this guide we will report examples for both of these possibilities whereas Java code examples is on the line of the material used in the Fall School class for Textual Entailment in Heidelberg; see their web site for further information and code updates: http://fallschool2013.cl.uni-heidelberg.de/. A basic maven project containing the _Hello World_ example as well as the examples contained in Appendix A can instead be downloaded from: http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/java_examples/myProject.tar.gz

We assume some familiarity with Unix-like command-line shells such as bash for Linux and the referenced operative system to be Ubuntu 12.04 LTS (http://www.ubuntu-it.org/download/). 

Questions about EOP should be directed to the EOP mailing list.


### Contents:

1. [Basic Installation](#Basic Installation)
2. [Hello World! Example](#Hello World! Example)
3. [Preprocessing data sets](#Preprocessing data sets)
4. [Annotating by using pre-trained models](#Annotating by using pre-trained models)
5. [Training new models](#Training new models)
6. [Evaluating the results](#Evaluating the results)
7. [Advanced Installation](#Advanced Installation)

Appendix A: [[Code examples | https://github.com/hltfbk/Excitement-Open-Platform/wiki/Step-by-Step-Tutorial:-Appendix-A]]  
Appendix B: [[Utility code | https://github.com/hltfbk/Excitement-Open-Platform/wiki/Step-by-Step-Tutorial:-Appendix-B]]  

Appendix C: Create your own knowledge resources
* [Distributional similarity](https://github.com/hltfbk/Excitement-Open-Platform/wiki/Step-by-step-tutorial,--Distributional-similarity)
* [Wikipedia lexical miner](https://github.com/hltfbk/Excitement-Open-Platform/wiki/Step-by-step-tutorial,--Wikipedia-lexical-miner)



## 1. <a name="Basic Installation"></a>Basic Installation

The basic installation is for users who want to start using EOP from now and it requires PCs with 4GB of RAM installed. The Basic Installation is then the preliminary step for the Advanced Installation.  

Installation, main steps:

  1a. [Installing tools and environments](#Installing tools and environments)  
  1b. [Obtaining the EOP code and installing it](#Obtaining the EOP code and installing it)  

### 1a.  <a name="Installing tools and environments"></a>Installing tools and environments

EOP is written for Java 1.7+. If your JVM is older than 1.7, then you should upgrade. The same thing for Apache Maven given that EOP requires version 3.0.x and older version might not work. The necessity to install some tools like Maven itself or environments like Eclipse depends on the modality being used to run EOP: ![api][api_image] vs ![cli][cli_image]. Following we report the list of the tools required to run EOP whreas a note after the name of the tool (i.e. ![api][api_image] or ![cli][cli_image]) let users know if that tool is necessary for the chosen EOP modality.

This is the list of the tools and environments needed by EOP:

* Java 1.7 ![api][api_image] ![cli][cli_image]
* Eclipse + m2e Maven plugin (Juno or later) ![api][api_image]
* Maven tool (3.x or later) ![cli][cli_image]



**Installing Java 1.7:** Java is a programming language and computing platform first released by Sun Microsystems in 1995. There are lots of applications like EOP that will not work unless you have Java installed. Regardless of your operating system, you will need to install some Java virtual machine (JVM). Given that we want to use Eclipse for Java development, then we need to install the Java Development Kit JDK (the JDK includes--among other useful things--the source code for the standard Java libraries). There are several sources for JDK. Here are some of the more common/popular ones (listed alphabetically):

There are two ways of installing Java in Ubuntu:
* Using Ubuntu Software Center  
* Download Git and then install manually:  
  * IBM JDK (http://www.ibm.com/developerworks/java/jdk/index.html)
  * OpenJDK (http://openjdk.java.net/)
  * Oracle JDK  (http://www.oracle.com/technetwork/java/javase/downloads/index.html)


**Installing Eclipse:** Installing Eclipse is relatively easy, but does involve a few steps and software from at least two different sources. Eclipse is a Java-based application and, as such, requires a Java runtime environment (JRE) in order to run. 

There are two ways of installing Eclipse IDE in Ubuntu:
  * Using Ubuntu Software Center
  * Download  Eclipse IDE package and then install manually (http://www.eclipse.org/juno/)

In addition to Eclipse we would need to install m2e Maven plugin. Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), we use Maven to manage the EOP project's build and test. The goal of the m2e project is to provide a first-class Apache Maven support in the Eclipse IDE, making it easier to edit Maven's pom.xml, run a build from the IDE and much more. Any “Eclipse for Java” later than “Juno” version already has this plug-in pre-installed whereas if you have installed Eclipse Juno you would need to install m2e separately: http://www.eclipse.org/m2e/


**Installing Maven tool:** Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), we use Maven to manage the EOP project's build and test. Maven tool (3.x or later) is required to use EOP and you can download and install it from its web site: http://maven.apache.org/


### 1b.  <a name="Obtaining the EOP code and installing it"></a>Obtaining the EOP code and installing it

EOP functionalities are accessible both via ![api][api_image] and ![cli][cli_image]. Using EOP via ![api][api_image] involves using the EOP maven dependencies in the users code whereas the command line can be used by downloading the EOP archive zip file and installing it. These are the two possible choices:

* [EOP archive zip file distribution](#EOP archive zip file distribution) ![cli][cli_image]
* [EOP maven artifacts distribution](#EOP maven artifacts distribution) ![api][api_image]


#### <a name="EOP archive zip file distribution"></a>EOP archive zip file distribution

This is the distribution for users who want to use EOP via ![cli][cli_image].

  * Download the **Excitement-Open-Platform-{_version_}.tar.gz** archive file from:  
  https:&zwnj;//github.com/hltfbk/Excitement-Open-Platform/archive/v{_version_}.tar.gz

  where version refers to the EOP release version you want to install (e.g. 1.1.0).

  * Copy the archive file from the directory where it has been saved into the directory where you want to have it, e.g. your programs directory under your home:
  ```
  > cp Excitement-Open-Platform-{version}.tar.gz ~/programs/
  ```

  * Go into the programs directory and extract/unpack it, i.e.
  ```
  > cd ~/programs/
  > tar -xvzf Excitement-Open-Platform-{version}.tar.gz
  ```

It will create the directory **Excitement-Open-Platform-{_version_}** containing the source code.


**Building the EOP code**: To compile the source code and "assembly" the produced files, directories and the needed dependencies, the maven tool needs to be used:

Go into the Excitement-Open-Platform-{_version_} directory, i.e.

```
> cd Excitement-Open-Platform-{version}
```

Then, build the EOP code using the maven command, i.e.

```
> mvn package assembly:assembly
```

It creates a directory called target directory in Excitement-Open-Platform-{_version_} containing a zip file (i.e. eop-{_version_}-bin.zip) of the generated binary code.

Go into the target directory, i.e.

```
> cd target
```

and from this directory unzip the new Zip File created before (eop-{_version_}-bin.zip), i.e.

```
> unzip eop-{version}-bin.zip
```

It creates a new directory (i.e. EOP-{_version_}) containing the binary files (i.e. jar files) that you have to use to run EOP.


**Installing the EOP resources**: Resources like WordNet and Wikipedia as well as the configuration files of the platform and the pre-trained models are distributed in a separated archive file that has to be download and unpack before using it:

* Follow this link to download the archive file of the resources:  
http:&zwnj;//hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/{version}.tar/eop-resources-{version}.tar.gz

* Copy the archive file into the **EOP-{_version_}** directory created in the previous point, e.g.

  ```
  > cp eop-resources-{version}.tar.gz ~/programs/Excitement-Open-Platform-{version}/target/EOP-{version}/eop-resources-{version}.tar.gz
  ```

* From the **EOP-{_version_}** directory where the archive file has been saved, extract/unpack it, i.e.

  ```
  > cd  ~/programs/Excitement-Open-Platform-{version}/target/EOP-{version}/
  > tar -xvzf eop-resources-{version}.tar.gz
  ```

It will create the directory **eop-resources-{_version_}** containing all the needed files.


#### <a name="EOP maven artifacts distribution"></a>EOP maven artifacts distribution

EOP is also distributed via the EOP maven artifactory repository. Maven artifacts include the binary code, the sources code and the javadoc jars. All what you would need to do is to specify a dependency to EOP in the pom.xml file of your project; all transient dependencies are resolved automatically.

```
<dependencies>
  <dependency>
    <groupId>eu.excitementproject</groupId>
    <artifactId>core</artifactId>
    <version>{version}</version>
  </dependency>
</dependencies>
```

where version is the EOP version, e.g. 1.1.0.  

Whenever a project has a dependency upon an artifact, Maven will first attempt to use a local copy of the specified artifact. If that artifact does not exist in the local repository, it will then attempt to download from a remote repository. The repository elements within a POM specify those alternate repositories to search. To use EOP the following repository has to be included into the pom.xml file of your project in addition to the dependency that we have reported above:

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

You will see an example on how to use these dependencies in Section [Hello World! Example](#Hello World! Example).


**Installing the EOP resources**: Resources like WordNet and Wikipedia as well as the configuration files of the platform and the pre-trained models are distributed in a separated archive file that has to be download and unpack before using it:

* Follow this link to download the archive file of the resources:  
http:&zwnj;//hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/{version}.tar/eop-resources-{version}.tar.gz

* Copy it just next to your programs directory into your home would be fine, e.g. 

  ```
  > cp eop-resources-{version}.tar.gz ~/programs/
  ```

* extract/unpack it, i.e.

  ```
  > cd  ~/programs/
  > tar -xvzf eop-resources-{version}.tar.gz
  ```

It will create the directory **eop-resources-{_version_}** containing all the needed files.




## 2. <a name="Hello World! Example"></a>Hello World! Example

We dedicated an entire section to an example showing how to annotate a T/H pair with EOP. Running it it also a good way to check if the Basic Installation works correctly. The proposed example involves running both a linguistic analysis pipeline (LAP) for pre-processing that T/H pair and an entailment decision algorithms (EDA) to see if an entailment relation exists between T and H. More in details this task can be split in the following main steps:

1. Pre-processing a given T/H pair by calling a LAP
2. Initialize an EDA with configuration & pre-trained model
3. Using the selected EDA to see if an entailment relations exists between T and H

We will propose this example by ![api][api_image] and ![cli][cli_image].


#### Application Program Interface (![api][api_image])

This section shows, with minimal code, how to annotate entailment relation via ![api][api_image]. We will use Eclipse IDE to write and run the code.

1. Open Eclipse IDE  
2. In Eclipse, navigate to File > New > Other… in order to start the project creation wizard.  
<p>
![eclipse_image1](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image1.jpg)
</p>  
3. Scroll to the Maven folder, open it, and choose Maven Project. Then choose Next.  
<p>
![eclipse_image](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image2.jpg)  
</p>
4. Choose to Create a simple project. For the purposes of this tutorial, we will choose the simple project. This will create a basic, Maven-enabled Java project. Leave other options as is, and click Next.
<p>
![eclipse_image3](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image3.jpg)  
</p>
5. Now, you will need to enter information regarding the Maven Project you are about to create. Visit the Maven documentation for a more in-depth look at the Maven Coordinates (http://maven.apache.org/pom.html#Maven_Coordinates). Basically, the Group Id should correspond to your organization name, and the Artifact Id should correspond to the project’s name. The version is up to your discretion as is the packing and other fields. Fill out the appropriate information, and click Finish.  
<p>
![eclipse_image8](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image8.jpg)  
</p>
6. At this point your project should have been created. We will place our Java code in /src/main/java. 
<p>
![eclipse_image4](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image4.jpg)
</p>
7. Open the pom.xml file to view the structure Maven has set up. In this file, you can see the information entered in Step 5. Now we have to specify the EOP dependencies and the repository where they are into the pom.xml file.  
<p>
![eclipse_image6](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image6.jpg)
8. Always in Eclipse, navigate to src/main/java > New > Class in order to start writing your code. You can name it as Ex0.  
<p>
![eclipse_image10](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image10.jpg)
</p>
9. Add the following code into the page of the created Java class; here to make the example easier we will not create a package for our Java class but we will use the default one.  

 ```
import java.io.File;
import org.apache.log4j.BasicConfigurator;
import org.apache.log4j.Level;
import org.apache.log4j.Logger;
import org.apache.uima.cas.CASException;
import org.apache.uima.jcas.JCas;
import org.uimafit.util.JCasUtil;
import de.tudarmstadt.ukp.dkpro.core.api.segmentation.type.Token;
import de.tudarmstadt.ukp.dkpro.core.api.syntax.type.dependency.Dependency;
import eu.excitementproject.eop.lap.LAPAccess;
import eu.excitementproject.eop.lap.LAPException;
import eu.excitementproject.eop.lap.PlatformCASProber;
import eu.excitementproject.eop.lap.dkpro.MaltParserEN;
import eu.excitementproject.eop.lap.dkpro.TreeTaggerEN;
/**
* Hello World to introduce a minimal "running" example for EOP. It consists of 3 steps:
* 1. Doing pre-processing by calling a LAP
* 2. Initialize an EDA with configuration & pre-trained model
* 3. Annotating entailment relations with the selected EDA
*/
public class Ex0 {

  public static void main( String[] args ) {

    // init logs
    BasicConfigurator.resetConfiguration();
    BasicConfigurator.configure();
    Logger.getRootLogger().setLevel(Level.WARN);
    //
    System.out.println( "Hello World!" );
    //
    // Here's T-H of this Hello World code.
    String text = "The students had 15 hours of lectures and practice sessions on the topic of Textual Entailment.";
    String hypothesis = "The students must have learned quite a lot about Textual Entailment.";
    //
    // Minimal "running" example for Excitement open platform EDAs (Entailment Decision Algorithms)
    // Basically, it is 3 steps:
    // 1. Doing pre-processing by calling a LAP
    // 2. Initialize an EDA with configuration & pre-trained model
    // 3. Annotating entailment relations with the selected EDA
    //
    //
    // 1) Do pre-processing, via an LAP.
    // Here, it runs one pipeline based on OpenNLPTaggerEN.
    System.out.println( "Running LAP for the T-H pair." );
    JCas annotated_THpair = null;
    try {
            LAPAccess lap = new OpenNLPTaggerEN(); // make a new OpenNLP based LAP
            //LAPAccess lap = new MaltParserEN(); // make a new MaltParser based LAP 
            annotated_THpair = lap.generateSingleTHPairCAS(text, hypothesis); // ask it to process this T-H.
    } catch (LAPException e) {
            System.err.print(e.getMessage());
            System.exit(1);
    }
    //
    //
    // 2) Initialize an EDA with a configuration (& corresponding model)
    // (Model path is given in the configuration file.)
    System.out.println("Initializing the EDA.");
    EDABasic<ClassificationTEDecision> eda = null;
    try {
            //Make sure that the path of the model in the configuration file below refers to:
            //the directory where the models are: ~/programs/eop-resources-{version}/models/
            File configFile = new File("~/programs/eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml");  

            CommonConfig config = new ImplCommonConfig(configFile);
            eda = new MaxEntClassificationEDA();
            eda.initialize(config);
    } catch (Exception e) {
            System.err.print(e.getMessage());
            System.exit(1);         
    }
    //
    //
    // 3) Now, one input data is ready, and the EDA is also ready.
    // Call the EDA.
    System.out.println("Calling the EDA for decision.");
    TEDecision decision = null; // the generic type that holds Entailment decision result
    try {
            decision = eda.process(annotated_THpair);
    } catch (Exception e) {
            System.err.print(e.getMessage());
            System.exit(1);         
    }
    System.out.println("Run complete: EDA returned decision: " + decision.getDecision().toString());
  }
}
 ```

10. Navigate to Ex0.java > Run As > Java Application to run the code.  
![eclipse_image12](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image12.jpg)  



#### Command line interface (![cli][cli_image])

Another way to run the example before is by using a command line standalone Java class, serving as a unique entry point to the EOP main included functionalities. The class that is located in the util package can call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA) and it is the simplest way to use EOP.

Then, go into the **EOP-{_version_}** directory, i.e.

```
> cd  ~/programs/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

and call the EOPRunner class with the needed parameters as shown in the example below. A complete list of EOPRunner parameters can be seen [[here|EOPRunner Command Line Parameters]]

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner 
     -config ./eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml 
     -test
     -text "The students had 15 hours of lectures and practice sessions on the topic of Textual Entailment." 
     -hypothesis "The students must have learned quite a lot about Textual Entailment."
     -output ./eop-resources-{version}/results/
```

where:
- **config** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **text** is the text.
- **hypothesis** is the hypothesis.
- **output** is the directory where the result file (results.xml) containing the prediction has to be stored. 

***




## 3. <a name="Preprocessing data sets"></a>Preprocessing data sets

All textual entailment algorithms requires some level of pre-processing; they are mostly linguistic annotations like sentence splitting, Part-of-Speech tagging, tokenization and dependency parsing.

EOP standardizes linguistic analysis modules in two ways: 

1. it has one common output data format 
2. it defines common interface that all pipelines needs to perform. 

* Common Data format 
EOP has borrowed one powerful abstraction that is called CAS (Common Analysis Structure). CAS is a data structure that is used in Apache UIMA. It has type system strong enough to represent any annotation, and metadata. CAS is the data output format in EOP linguistic analysis pipelines (LAPs). LAPs output their results in CAS and we can see CAS as a big container with type system that defines many annotations. 

* Common access interfaces 
In EOP, all pipelines are provided with the same set of “access methods”. Thus, regardless of your choice of the pipeline (e.g. tagger only pipeline, or tagging, parsing, and NER pipeline), they all react to the same set of common methods. 


#### Application Program Interface (![api][api_image])

LAPs implement the interface LAPAccess and the first step to pre-process data consists in initializing a LAP; in the current example we will see how to instantiate and use a LAP for the English language based on TreeTagger:

```
LAPAccess ttLap = null;
try {
  //ttLap = new TreeTaggerEN(); //this requires to have TreeTagger already installed
  ttLap = new OpenNLPTaggerEN();
} catch (LAPException e) {
  System.out.println("Unable to initiated LAP: " + e.getMessage());   
  System.exit(1);                   
}
```

Then we need to prepare the input file containing the T/H pairs and output directory. In the example the input file is the English RTE data set that is distributed as part of the _eop-resources_ file whereas the output directory is the _tmp_ directory: 

```
File f = new File("~/programs/eop-resources-{version}/data-set/English_dev.xml");
File outputDir = new File("/tmp/");
```

After that we call the method for file processing. This could take some time given that RTE data contains 800 T/H pairs. Each case, will be first annotated as a CAS, and then it will be serialized into one XMI file.  

```
try {
  ttLap.processRawInputFormat(f, outputDir);
} catch (LAPException e) {
  System.out.println("Failed to process EOP RTE data format: " + e.getMessage());  
  System.exit(1);                                 
}
```

The whole example is reported in Appendix A.



#### Command line interface (![cli][cli_image])

As usual we can use the standalone Java class, serving as a unique entry point to the EOP main included functionalities, to run the preprocessing.

Go into the **EOP-{_version_}** directory, i.e.

```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

Call the EOPRunner class with either of the following sets of parameters:

```
 -lap <LAP class>
 -language <the language for the LAP>
 -train|-test (indicate whether you want to do training or testing)
 -trainFile|-testFile <the file for preprocessing>
 -trainDir|-testDir <the directory where the LAP will write the xmi files>
```

or

```
 -config <configuration file -- make sure the LAP is specified in there>
 -train|-test (indicate whether you want to do training or testing)
 -trainFile|-testFile <the file for preprocessing>
 -trainDir|-testDir <the directory where the LAP will write the xmi files> -- OPTIONAL! (if these are given in the configuration file, no need for specifying them again)
```

Example:

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner 
       -config ./eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml 
       -train
       -trainFile ./eop-resources-{version}/data-set/English_dev.xml
```

where:
- **config** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **train** indicates that the system will perform training
- **trainFile** is the RTE-formatted data for the English development set.




## 4. <a name="Annotating by using pre-trained models"></a>Annotating by using pre-trained models


#### Application Program Interface (![api][api_image])

First we need an instance of an EDA (i.e. TIE EDA) and then we have to initialize it:

```
EDABasic eda = null;
try {
  eda = new MaxEntClassificationEDA();
  File configFile = new File("~/programs/eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml");
  CommonConfig config = new ImplCommonConfig(configFile);
  eda.initialize(config);
} catch (Exception e) {
  System.out.println("Failed to init the EDA: "+ e.getMessage());
  System.exit(1);
}
```

The EDA is ready now. Let's prepare one T-H pair and use it. Note that (as written in the configuration file), current configuration TreeTaggerEN Annotations.  

```
String text = "The sale was made to pay Yukos' US$ 27.5 billion tax bill, Yuganskneftegaz was originally sold for US$ 9.4 billion to a little known company Baikalfinansgroup which was later bought by the Russian state-owned oil company Rosneft.";

String hypothesis = "Baikalfinansgroup was sold to Rosneft.";
        
JCas thPair = null;
try {
  //LAPAccess lap = new TreeTaggerEN(); //this requires to have TreeTagger already installed
  LAPAccess lap = new OpenNLPTaggerEN();
  thPair = lap.generateSingleTHPairCAS(text, hypothesis); // ask it to process this T-H.
} catch (LAPException e) {
  System.err.print("LAP annotation failed:" + e.getMessage());
  System.exit(1);
}
```

The annotated pair has been added into the CAS. Call process() method to get Entailment decision.
Entailment decisions are represented with "TEDecision" class.  

```
TEDecision decision = null;
try {
  decision = eda.process(thPair);
} catch (Exception e) {
  System.err.print("EDA reported exception" + e.getMessage());
  System.exit(1);
}
```

And let's look at the result.  

```
DecisionLabel r = decision.getDecision();
System.out.println("The result is: " + r.toString());
```
        
We can call process() multiple times as much as you like. Once all is done, we should call the _shutdown_ method. 

```
eda.shutdown();
```

The whole example is reported in Appendix A.



#### Command line interface (![cli][cli_image])

Another way to run EOP by a command line standalone java class, serving as a unique entry point to the EOP main included functionalities. 

Go into the **EOP-{_version_}** directory, i.e.

```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

EOPRunner calls the specified LAP for pre-processing the data set and puts the produced files into the directory always specified in the EDA's configuration file by its own parameter (e.g. testDir). Before running EOPRunner you should check that that directory (e.g. /tmp/EN/test/) exists and in case create one (e.g. mkdir -p /tmp/EN/test/). After that you can call the EOPRunner class with either of the following sets of parameters:

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner 
     -config ./eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml
     -test
     -text "The sale was made to pay Yukos' US$ 27.5 billion tax bill, Yuganskneftegaz was originally sold for US$ 9.4 billion to a little known company Baikalfinansgroup which was later bought by the Russian state-owned oil company Rosneft."
     -hypothesis "Baikalfinansgroup was sold to Rosneft."
     -output ./eop-resources-{version}/results/
```

where:
- **config** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **text** the text portion of the text/hypothesis entailment pair.
- **hypothesis** the hypothesis portion of the text/hypothesis entailment pair.
- **output** is the directory where the result file (results.xml) containing the prediction has to be stored. 




## 5. <a name="Training new models"></a>Training new models


#### Application Program Interface (![api][api_image])

Training also requires the configuration file. We will load a configuration file first:
  
```
CommonConfig config = null;
try {
  File configFile = new File("~/programs/eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml");
  config = new ImplCommonConfig(configFile);
}
catch (ConfigurationException e) {
  System.out.println("Failed to read configuration file: "+ e.getMessage());
  System.exit(1);
}
```

Before calling start_training() we have to provide pre-processed training data. This EDA will train itself with the provided data that is pointed by trainDir.

```     
try {
  //LAPAccess ttLap = new TreeTaggerEN();//this requires to have TreeTagger already installed
  LAPAccess ttLap = new OpenNLPTaggerEN();
  Prepare input file, and output directory.
  File f = new File("~/programs/eop-resources-{version}/data-set/English_dev.xml");
  File outputDir = new File("/tmp/EN/dev/"); // as written in configuration!
  if (!outputDir.exists()) {
    outputDir.mkdirs();
  }
  ttLap.processRawInputFormat(f, outputDir);
} catch (LAPException e) {
  System.out.println("Training data annotation failed: " + e.getMessage());                         
  System.exit(1);
}
```

RTE3 should have been tagged and stored in the trainDir. Let's ask EDA to train itself.

```
try {
  EDABasic eda = null;
  eda = new MaxEntClassificationEDA();
  eda.startTraining(config); // This *MAY* take a some time.
} catch (Exception e) {
  System.out.println("Failed to do the training: "+ e.getMessage());
  System.exit(1);
}   
```

#### Command line interface (![cli][cli_image])

Another way to run EOP by a command line standalone java class.

Go into the **EOP-{_version_}** directory, i.e.

```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

EOPRunner calls the specified LAP for pre-processing the data set and puts the produced files into the directory always specified in the EDA's configuration file by its own parameter (e.g. trainDir). Before running EOPRunner you should check that that directory (e.g. /tmp/EN/dev/) exists and in case create one (e.g. mkdir -p /tmp/EN/dev/). After that you can call the EOPRunner class with either of the following sets of parameters:

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner 
   -config ./eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml
   -train
   -trainFile ./eop-resources-{version}/data-set/English_dev.xml
   -trainDir /tmp/EN/dev/
```

where:
- **config** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data. 
- **train** indicates that the system will perform training
- **trainFile** the file with training data (in RTE format).
- **trainDir** the directory for LAP's output. If this is already specified in the configuration file, no need to pass it as an argument here.




## 6. <a name="Evaluating the results"></a>Evaluating the results

The annotation produced by EDAs can be evaluated in terms of accuracy, Precision, Recall, and F1 measure. EOP provides an its implementation of such a scorer. 

#### Application Program Interface (![api][api_image])

EDAScorer is the class implementing the scorer. It can be used as in the example below:

```
/*
* @param inputFile is the name of the file containing the annotation to be evaluated
* @param outputFile is the name of the file containing the produced results
*/
public void scoreResults(String inputFile, String outputFile) {

    EDAScorer.score(new File(inputFile), outputFile);

}
```


#### Command line interface (![cli][cli_image])

Another way to run EOP by a command line standalone java class.

Go into the **EOP-{_version_}** directory, i.e.

```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

and call the EOPRunner class with the needed parameters as reported below, i.e.

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner 
   -score -results <ResultsFile>
```

where:
- **score** signals to the system to perform scoring
- **ResultsFile** is the file containing the annotated entailment relations.

The results are saved in a file having the same ResultsFile's name but with extension .xml.




## 7. <a name="Advanced Installation"></a>Advanced Installation

The advanced installation is for users with skills in computer science and that would like to exploit the full potentially of EOP. TreeTagger is a part-of-speech tagger that is essential for EOP German Linguistic processing pipelines, and also needed for some of English pre-processing: the examples reported in Appendix A require to have TreeTager installed. BIUTEE is instead the most powerful EDA in EOP and installing it needs to have at least 5GB of RAM. Before continuing with the next steps be sure that the basic installation has been already done. Please note that TreeTagger installation and BIUTEE installation are completely independent of each other.

  7a. [Installing TreeTagger](#Installing TreeTagger)  
  7b. [Installing BIUTEE](#Installing BIUTEE)


### 7a.  <a name="Installing TreeTagger"></a>Installing TreeTagger

TreeTagger is a tool for annotating text with part-of-speech and lemma information. It is essential for EOP German Linguistic processing pipelines, and also needed for some of English pre-processing. Excitement Open platform cannot ship TreeTagger given that it has its own license, which is not compatible with the EOP one. 

The rest of this page contain examples where OpenNLP can be used as an alternative to TreeTagger so that installing TreeTagger is not necessary. However TreeTagger can produce additional information then OpenNLP (i.e. lemma) and this can be required for example when you want to exploit external resources like Wordnet.


If you have decided to install TreeTagger, the first thing is reading the license agreement and agree with it:  http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/Tagger-Licence
Actual installation is almost automated with a script. (The script will force you to read the license agreement, and won’t process unless you agree with it). Installing TreeTagger requires these 3 steps:

1. Installing ant
2. Making a copy the build.xml file
3. Using the ant tool to download and install TreeTagger
4. Adding the TreeTagger Maven dependency


**Installing ant**: Apache Ant is a Java library and command-line tool whose mission is to drive processes described in build files as targets and extension points dependent upon each other. The main known usage of Ant is the build of Java applications. We use Ant to install the TreeTagger whereas Ant 1.8.x or later is required.

There are two ways of installing Ant in Ubuntu:
  * Using Ubuntu Software Center
  * Download Git and then install manually (http://ant.apache.org/)


**Making a copy the build.xml file**:
build.xml is a script provided by DKPro. (Thanks! DKPro.) and it will be used in the next step to install TreeTagger.

* Move into the home directory of your project (e.g. myProject) e.g.

  ``` 
  > cd ~/programs/myProject/
  ```

* Create the new directory treetagger, i.e.
  ```
  > mkdir -p src/scripts/treetagger/
  ```

* In this directory create a new file called build.xml with your favourite text editor. Then copy and paste the content of build.xml that we reported in Appendix B into the new file.


**Using the ant tool to download and install TreeTagger:**

* Move into the treetagger directory, i.e.

  ``` 
  > cd ~/programs/myProject/scripts/treetagger/
  ```

* Run the installation script by calling ANT build tool, i.e. 

  ```
  > ant local-maven 
  ```

This command will download and wrap the binary and models as Maven modules, and install it on your local Maven repository (i.e. ~/.m2/).

TreeTagger Installation will take sometime (about 1 minute). If it works successfully, it will output “BUILD SUCCESSFUL”. 


**Adding the TreeTagger maven dependency:**

If you have decided to use EOP via ![api][api_image] you have to add the following dependencies into the pom.xml file of your project:  
```
<!-- TreeTagger related dependencies -->
        <!-- You need to install TreeTagger -->
        <dependency>
                <groupId>de.tudarmstadt.ukp.dkpro.core</groupId>
                <artifactId>de.tudarmstadt.ukp.dkpro.core.treetagger-bin</artifactId>
                <version>20130228.0</version>
        </dependency>
        <dependency>
                <groupId>de.tudarmstadt.ukp.dkpro.core</groupId>
                <artifactId>de.tudarmstadt.ukp.dkpro.core.treetagger-model-de</artifactId>
                <version>20121207.0</version>
        </dependency>
        <dependency>
                <groupId>de.tudarmstadt.ukp.dkpro.core</groupId>
                <artifactId>de.tudarmstadt.ukp.dkpro.core.treetagger-model-en</artifactId>
                <version>20111109.0</version>
        </dependency>
        <dependency>
                <groupId>de.tudarmstadt.ukp.dkpro.core</groupId>
                <artifactId>de.tudarmstadt.ukp.dkpro.core.treetagger-model-it</artifactId>
                <version>20101115.0</version>
        </dependency>
        <!-- end of TreeTagger related dependencies -->
```

where **20130228.0** is the version of the artifact **treetagger-bin** that has been installed. To know the version of the software that has been installed on your machine you have to take a look at the  artifact installed in your maven local repository in the .m2 directory, i.e.

```
> ls ~/.m2/repository/de/tudarmstadt/ukp/dkpro/core/de.tudarmstadt.ukp.dkpro.core.treetagger-bin/
20130228.0
```

**20130228.0** is really the version of the artifact that has been installed and this is the version that has to be reported as part of the dependency information. **20101115.0** is instead the version of the Italian model **treetagger-model-it**. To see that:
```
> ls ~/.m2/repository/de/tudarmstadt/ukp/dkpro/core/de.tudarmstadt.ukp.dkpro.core.treetagger-model-it/
20101115.0
```

The same check should be done for the other two models: **treetagger-model-de**, **treetagger-model-en**.


If you decided to use EOP via ![cli][cli_image] you have to uncomment the above TreeTagger dependencies in the pom.xml file of the LAP module and rebuild the code:

* Open with your favourite text editor (e.g. emacs) the pom.xml file that is in the directory **Excitement-Open-Platform-{_version_}/lap/** and uncomment the TreeTagger dependencies.

* Check if the TreeTagger dependency versions (e.g. **20130228.0**) reported in the pom file really correspond to the artifacts installed in your local maven repository in the .m2 directory. To do that we can follow the procedure that has also been reported when using EOP via API, e.g.

 ```
> ls ~/.m2/repository/de/tudarmstadt/ukp/dkpro/core/de.tudarmstadt.ukp.dkpro.core.treetagger-bin/
20130228.0
 ```

* Go into the Excitement-Open-Platform-{_version_} directory, i.e.

  ```
  > cd Excitement-Open-Platform-{version}
  ```

* Then, build the code as usual by using the maven command, i.e.

  ```
  > mvn package assembly:assembly
  ```


### 7b.  <a name="Installing BIUTEE"></a>Installing BIUTEE

BIUTEE is a transformation-based EDA, provided now as part of the Excitement Open Platform (EOP). This EDA requires a specific LAP, provided as part of its package. To install BIUTEE we refer you to this link for further information: https://github.com/hltfbk/Excitement-Open-Platform/wiki/BIUTEE

