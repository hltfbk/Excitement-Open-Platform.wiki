# web page under construction

This guide explains how to set up and use EOP. It offers step-by-step instructions to download, install, configure, and run EOP code and its related support resources and tools. It has been thought for users who want to use the software platform as it is whereas developers who want to contribute to the code have to follow the instruction reported in the developers distribution page accessible from the menu bar on the right.   

The EOP library contains several components for preprocessing data and for annotating textual entailment relations. Components for pre-processing allow for annotating data with useful information (e.g. lemma, part-of-speech) whereas textual entailment components allow for training new models end then using them to annotate entailment relations in new data. 

Each of these facilities is accessible via the EOP application program interface (API). In addition, a command line interface (CLI) is provided for convenience of experiments and training. In the rest of this guide we will report examples for both of these possibilities whereas Java code examples have been taken from the material used in the Fall School class for Textual Entailment in Heidelberg (http://fallschool2013.cl.uni-heidelberg.de/). We assume some familiarity with Unix-like command-line shells such as bash for Linux and the referenced operative system to be Ubuntu 12.04 LTS (http://www.ubuntu-it.org/download/). 

Questions about EOP should be directed to the EOP mailing list.


### Contents:

1. [Basic Installation](#Basic Installation)
2. [Hello World! Example](#Hello World! Example)
3. [Advanced Installation](#Advanced Installation)
4. [Preprocessing data sets](#Preprocessing data sets)
5. [Annotating by using pre-trained models](#Annotating by using pre-trained models)
6. [Training new models](#Training new models)
7. [Evaluating the results](#Evaluating the results)
8. [Sharing the results](#Sharing the results)
9. [Appendix A: Code examples](#Appendix A)
10. [Appendix B: Additional code](#Appendix B)

***



## 1. <a name="Basic Installation"></a>Basic Installation

The basic installation is for users who want to start using EOP from now and it requires PCs with 4GB of RAM installed. The Basic Installation is then the preliminary step for the Advanced Installation.  

Installation, main steps:

  1a. [Installing tools and environments](#Installing tools and environments)  
  1b. [Obtaining the EOP code and installing it](#Obtaining the EOP code and installing it)  
  1c. [Installing TreeTagger](#Installing TreeTagger)  


### 1a.  <a name="Installing tools and environments"></a>Installing tools and environments

EOP is written for Java 1.7+. If your JVM is older than 1.7, then you should upgrade. The same thing for Apache Maven given that EOP requires version 3.0.x and older version might not work. The necessity to install some tools like Maven itself or environments like Eclipse depends on the modality being used to run EOP: application program interface (API) vs command line interface (CLI). Following we report the list of the tools required to run EOP whreas a note after the name of the tool (i.e. API or CLI) let users know if that tool is necessary for the chosen EOP modality.

This is the list of the tools and environments needed by EOP:

* Java 1.7 ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/api_image2.jpg) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/cli_image.jpg)
* Ant (1.8.x or later) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/api_image2.jpg) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/cli_image.jpg)
* Eclipse + m2e Maven plugin (Juno or later) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/api_image2.jpg)
* Maven tool (3.x or later) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/cli_image.jpg)



**Installing Java 1.7:** Java is a programming language and computing platform first released by Sun Microsystems in 1995. There are lots of applications like EOP that will not work unless you have Java installed. Regardless of your operating system, you will need to install some Java virtual machine (JVM). Given that we want to use Eclipse for Java development, then we need to install the Java Development Kit JDK (the JDK includes--among other useful things--the source code for the standard Java libraries). There are several sources for JDK. Here are some of the more common/popular ones (listed alphabetically):

There are two ways of installing Java in Ubuntu:
* Using Ubuntu Software Center  
* Download Git and then install manually:  
  * IBM JDK (http://www.ibm.com/developerworks/java/jdk/index.html)
  * OpenJDK (http://openjdk.java.net/)
  * Oracle JDK  (http://www.oracle.com/technetwork/java/javase/downloads/index.html)


**Installing Ant:** Apache Ant is a Java library and command-line tool whose mission is to drive processes described in build files as targets and extension points dependent upon each other. The main known usage of Ant is the build of Java applications. We use Ant to install the TreeTagger (i.e. a tool for annotating text with part-of-speech and lemma information) that can be used to pre-process data sets.

There are two ways of installing Ant in Ubuntu:
  * Using Ubuntu Software Center
  * Download Git and then install manually (http://ant.apache.org/)



**Installing Eclipse:** Installing Eclipse is relatively easy, but does involve a few steps and software from at least two different sources. Eclipse is a Java-based application and, as such, requires a Java runtime environment (JRE) in order to run. 

There are two ways of installing eclipse IDE in Ubuntu:
  * Using Ubuntu Software Center
  * Download  Eclipse IDE package and then install manually (http://www.eclipse.org/juno/)

In addition to Eclipse we would need to install m2e Maven plugin. Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), we use Maven to manage the EOP project's build and test. The goal of the m2e project is to provide a first-class Apache Maven support in the Eclipse IDE, making it easier to edit Maven's pom.xml, run a build from the IDE and much more. Any “Eclipse for Java” later than “Juno” version already has this plug-in pre-installed whereas if you have installed Eclipse Juno you would need to install m2e separately: http://www.eclipse.org/m2e/


**Installing Maven tool:** Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), we use Maven to manage the EOP project's build and test. Maven tool (3.x or later) is required to use EOP and you can download and install it from its web site: http://maven.apache.org/


### 1b.  <a name="Obtaining the EOP code and installing it"></a>Obtaining the EOP code and installing it

EOP functionalities are accessible both via its application program interface (API) and a command line interface (CLI). Using EOP via API involves using the EOP maven dependencies in the users code whereas the command line can be used by downloading the EOP archive zip file and installing it. These are the two possible choices:

* [EOP archive zip file distribution](#EOP archive zip file distribution) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/cli_image.jpg)
* [EOP maven artifacts distribution](#EOP maven artifacts distribution) ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/api_image2.jpg)


#### <a name="EOP archive zip file distribution"></a>EOP archive zip file distribution

This is the distribution for users who want to use EOP via the command line interface (CLI).

  * Download the [Excitement-Open-Platform-1.0.2.tar.gz](http://hlt-services4.fbk.eu:8080/artifactory/simple/zip-releases/Excitement-Open-Platform-1.0.2.tar.gz) archive file of the code.

  * Copy the archive file from the directory where it has been saved into the directory where you want to have it, e.g. your programs directory under your home:
```
> cp Excitement-Open-Platform-1.0.2.tar.gz ~/programs/
```

  * Go into the programs directory and extract/unpack it, i.e.
```
> cd ~/programs/
> tar -xvzf Excitement-Open-Platform-1.0.2.tar.gz
```

It will create the directory **Excitement-Open-Platform-1.0.2** containing the source code.

**Installing the EOP resources**: Resources like WordNet and Wikipedia as well as the configuration files of the platform and the pre-trained models are distributed in a separated archive file that has to be download and unpack before using it:

* Click on this link [eop-resources-1.0.2.tar.gz](http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/1.0.2.tar/eop-resources-1.0.2.tar.gz) to download the archive file of the resources.

* Copy the archive file into the EOP-1.0.2 directory created in the previous point, e.g.

```
> cp eop-resources-1.0.2.tar.gz 
~/programs/Excitement-Open-Platform-1.0.2/target/EOP-1.0.2/eop-resources-1.0.2.tar.gz
```

* From the EOP-1.0.2 directory where the archive file has been saved, extract/unpack it, i.e.

```
> cd  ~/programs/Excitement-Open-Platform-1.0.2/target/EOP-1.0.2/
> tar -xvzf eop-resources-1.0.2.tar.gz
```

It will create the directory eop-resources-1.0.2 containing all the needed files.


#### <a name="EOP maven artifacts distribution"></a>EOP maven artifacts distribution

EOP is also distributed via the EOP maven artifactory repository. Maven artifacts include the binary code, the sources code and the javadoc jars. All what you would need to do is to specify a dependency to EOP in the pom.xml file of your project; all transient dependencies are resolved automatically.

```
<dependencies>
  <dependency>
    <groupId>eu.excitementproject</groupId>
    <artifactId>core</artifactId>
    <version>1.0.1</version>
  </dependency>
</dependencies>
```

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

You will see an example on how to use these dependencies in Section [Hello Word! Example](#Hello Word! Example).


**Installing the EOP resources**: Resources like WordNet and Wikipedia as well as the configuration files of the platform and the pre-trained models are distributed in a separated archive file that has to be download and unpack before using it:

* Click on this link [eop-resources-1.0.2.tar.gz](http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/1.0.2.tar/eop-resources-1.0.2.tar.gz) to download the archive file of the resources.

* Copy it just next to your programs directory into your home would be fine, e.g. 

```
> cp eop-resources-1.0.2.tar.gz ~/programs/
```

* extract/unpack it, i.e.

```
> cd  ~/programs/
> tar -xvzf eop-resources-1.0.2.tar.gz
```

It will create the directory eop-resources-1.0.2 containing all the needed files.


### 1c.  <a name="Installing TreeTagger"></a>Installing TreeTagger

TreeTagger is a tool for annotating text with part-of-speech and lemma information. It is essential for EOP German Linguistic processing pipelines, and also needed for some of English pre-processing. Excitement Open platform cannot ship TreeTagger given that it has its own license, which is not compatible with the EOP one. 

So you have to install TreeTagger yourself, after reading the license agreement and agree with it:  http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/Tagger-Licence
Actual installation is almost automated with a script. (The script will force you to read the license agreement, and won’t process unless you agree with it). Installing TreeTagger requires these 3 steps:

1. Making a copy the build.xml file
2. Using the ant tool to download and install TreeTagger
3. Adding the TreeTagger Maven dependency into the pom.xml file


**Making a copy the build.xml file**:
build.xml is a script provided by DKPro. (Thanks! DKPro.) and it will be used in the next step to install TreeTagger. We reported the content of this file in Appendix A. You can copy and paste its content into a new file build.xml that you can create on your PC. (e.g. the tmp directory).


**Using the ant tool to download and install TreeTagger:**

* Move into the directory containing the build.xml file (e.g. the tmp directory), e.g.

``` 
> cd /tmp/
```

* Run the installation script by calling ANT build tool, i.e. 
```
> ant local-maven 
```

This command will download and wrap the binary and models as Maven modules, and install it on your local Maven repository (on your computer, only). It will take some time. If you face some error, like "MD5SUM mismatch", please see the last section of this document. 

TreeTagger Installation will take sometime (about 1 minute). If it works successfully, it will output “BUILD SUCCESSFUL”. 


**Adding the TreeTagger maven dependency:**

If you have decided to use EOP via API you have to add the following dependencies into the pom.xml file of your project whereas when you decided to use it via CLI you have to uncomment those dependencies in the pom.xml file of the EOP distribution.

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

You will see an example on how to use these dependencies in Section [Hello Word! Example](#Hello Word! Example).




## 2. <a name="Hello World! Example"></a>Hello World! Example

We dedicated an entire section to an example showing how to annotate a T/H pair with EOP. Running it it also a good way to check if the Basic Installation works correctly. The proposed example involves running both a linguistic analysis pipeline (LAP) for pre-processing that T/H pair and an entailment decision algorithms (EDA) to see if an entailment relation exists between T and H. More in details this task can be split in the following main steps:

1. Pre-processing a given T/H pair by calling a LAP
2. Initialize an EDA with configuration & pre-trained model
3. Using the selected EDA to see if an entailment relations exists between T and H

We will propose this example by using the EOP application program interface (API) and the EOP command line interface (CLI).


#### Application Program Interface (API)

This section shows, with minimal code, how to annotate entailment relation via API. We will use Eclipse IDE to write and run the code.

1. Open Eclipse IDE
2. In Eclipse, navigate to File > New > Other… in order to start the project creation wizard.  
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image1.jpg)
</p>  
3. Scroll to the Maven folder, open it, and choose Maven Project. Then choose Next.  
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image2.jpg)  
</p>
4. Choose to Create a simple project. For the purposes of this tutorial, we will choose the simple project. This will create a basic, Maven-enabled Java project. Leave other options as is, and click Next.
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image3.jpg)  
</p>
5. Now, you will need to enter information regarding the Maven Project you are about to create. Visit the Maven documentation for a more in-depth look at the Maven Coordinates (http://maven.apache.org/pom.html#Maven_Coordinates). Basically, the Group Id should correspond to your organization name, and the Artifact Id should correspond to the project’s name. The version is up to your discretion as is the packing and other fields. Fill out the appropriate information, and click Finish.  
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image8.jpg)  
</p>
6. At this point your project should have been created. We will place our Java code in /src/main/java. 
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image4.jpg)
</p>
7. Open the pom.xml file to view the structure Maven has set up. In this file, you can see the information entered in Step 5. Now we have to specify these dependencies in the pom.xml file:
  * the EOP dependencies and the repository where they are into the pom.xml file they are in Section: EOP maven artifacts distribution.  
<p>
 ![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image6.jpg)
</p>
  * the TreeTagger dependencies as described in Section: Installing TreeTagger.  
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image7.jpg)
</p>
8. Always in Eclipse, navigate to src/main/java > New > Class in order to start writing your code. You can name it as Ex0.  
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image10.jpg)
</p>
9. Add the following code into the page of the created Java class; here to make the example easier we will not create a package for our Java class but we will use the default one.  
**Java code:**
```
import java.io.File;

import org.apache.log4j.BasicConfigurator;
import org.apache.log4j.Level;
import org.apache.log4j.Logger;
import org.apache.uima.jcas.JCas;

import eu.excitementproject.eop.common.EDABasic;
import eu.excitementproject.eop.common.TEDecision;
import eu.excitementproject.eop.common.configuration.CommonConfig;
import eu.excitementproject.eop.core.ClassificationTEDecision;
import eu.excitementproject.eop.core.ImplCommonConfig;
import eu.excitementproject.eop.core.MaxEntClassificationEDA;
import eu.excitementproject.eop.lap.LAPAccess;
import eu.excitementproject.eop.lap.LAPException;
import eu.excitementproject.eop.lap.dkpro.OpenNLPTaggerEN;
import eu.excitementproject.eop.lap.dkpro.MaltParserEN;

/**
* A simple, minimal code that runs one LAP & EDA.
*
* @author Gil
*
*/
public class Ex0
{
    public static void main( String[] args )
    {

            // init logs
            BasicConfigurator.resetConfiguration();
            BasicConfigurator.configure();
            Logger.getRootLogger().setLevel(Level.WARN);

        System.out.println( "Hello World!" );
        
        // Here's T-H of this welcome code.
        String text = "The students had 15 hours of lectures and practice sessions on the topic of Textual Entailment.";
        String hypothesis = "The students must have learned quite a lot about Textual Entailment.";
        // Minimal "running" example for Excitement open platform EDAs (Entailment Decision Algorithms)
        // Basically, it is 3 steps:
        // 1. Doing pre-processing by calling a LAP
        // 2. Initialize an EDA with configuration & pre-trained model
        // 3. Annotating entailment relations with the selected EDA
        
        
        // 1) Do pre-processing, via an LAP.
        // Here, it runs one pipeline based on OpenNLPTaggerEN.
        System.out.println( "Running LAP for the T-H pair." );
        JCas annotated_THpair = null;
        try {
                LAPAccess lap = new OpenNLPTaggerEN(); // make a new OpenNLP based LAP
                //LAPAccess lap = new MaltParserEN(); // make a new MaltParser based LAP 
                annotated_THpair = lap.generateSingleTHPairCAS(text, hypothesis); // ask it to process this T-H.
        } catch (LAPException e)
        {
                System.err.print(e.getMessage());
                System.exit(1);
        }

        // 2) Initialize an EDA with a configuration (& corresponding model)
        // (Model path is given in the configuration file.)
        System.out.println("Initializing the EDA.");
        EDABasic<ClassificationTEDecision> eda = null;
        try {
                // TIE (MaxEntClassificationEDA): a simple configuration with no knowledge resource.
                // extracts features from lemma, tokens and parse tree and use them as features.

                File configFile = new File("~/programs/eop-resources-1.0.2/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml");

                //File configFile = new File("~/programs/eop-resources-1.0.2/configuration-files/MaxEntClassificationEDA_Base+TP_EN.xml");  

                CommonConfig config = new ImplCommonConfig(configFile);
                eda = new MaxEntClassificationEDA();
                eda.initialize(config);
        } catch (Exception e)
        {
                System.err.print(e.getMessage());
                System.exit(1);         
        }
        
        // 3) Now, one input data is ready, and the EDA is also ready.
        // Call the EDA.
        System.out.println("Calling the EDA for decision.");
        TEDecision decision = null; // the generic type that holds Entailment decision result
        try {
                decision = eda.process(annotated_THpair);
        } catch (Exception e)
        {
                System.err.print(e.getMessage());
                System.exit(1);         
        }
        System.out.println("Run complete: EDA returned decision: " + decision.getDecision().toString());
    }
}
```
10. Navigate to Ex0.java > Run As > Java Application to run the code.
<p>
![EOP_Repository](https://raw.github.com/hltfbk/Excitement-Open-Platform/gh-pages/wiki-images/step-by-step-tutorial/eclipse_image12.jpg)
</p>

#### Command line interface (CLI)

Another way to run the example before is by using a command line standalone Java class, serving as a unique entry point to the EOP main included functionalities. The class that is located in the gui directory can call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA) and it is the simplest way to use EOP.

The first thing to do is to open with your favourite text editor (e.g. emacs) pom.xml file that is in the directory Excitement-Open-Platform-1.0.2/ and uncomment the TreeTagger dependencies, i.e.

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

Then, go into the EOP-1.0.2 directory, i.e.

```
> cd  ~/programs/Excitement-Open-Platform-1.0.2/target/EOP-1.0.2/
```

and call the Demo class with the needed parameters as reported below, i.e.

```
> java -Djava.ext.dirs=../EOP-1.0.2/ eu.excitementproject.eop.gui.Demo -config
./eop-resources-1.0.2/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml -test
-text "The students had 15 hours of lectures and practice sessions on the topic of Textual Entailment." -hypothesis "The students must have learned quite a lot about Textual Entailment."
-output ./eop-resources-1.0.2/results/
```

where:
- **MaxEntClassificationEDA_Base+OpenNLP_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **text** is the text.
- **hypothesis** is the hypothesis.
- **output** is the directory where the result file (results.xml) containing the prediction has to be stored. 

***




## 3. <a name="Advanced Installation"></a>Advanced Installation

The advanced installation is for users with skills in computer science and that would like to exploit the full potentially of EOP. This installation requires a minimal amount of RAM of 5GB and this is the installation needed by the BIUTEE EDA to run. Before continuing with the next steps be sure that the basic installation has been already done.

* step1
* step2




## 4. <a name="Preprocessing data sets"></a>Preprocessing data sets

All textual entailment algorithms requires some level of pre-processing; they are mostly linguistic annotations like sentence splitting, Part-of-Speech tagging, tokenization and dependency parsing.

EOP standardizes linguistic analysis modules in two ways: 

1. it has one common output data format 
2. it defines common interface that all pipelines needs to perform. 

* Common Data format 
EOP has borrowed one powerful abstraction that is called CAS (Common Analysis Structure). CAS is a data structure that is used in Apache UIMA. It has type system strong enough to represent any annotation, and metadata. CAS is the data output format in EOP linguistic analysis pipelines (LAPs). LAPs output their results in CAS and we can see CAS as a big container with type system that defines many annotations. 

* Common access interfaces 
In EOP, all pipelines are provided with the same set of “access methods”. Thus, regardless of your choice of the pipeline (e.g. tagger only pipeline, or tagging, parsing, and NER pipeline), they all react to the same set of common methods. 


#### Application Program Interface (API)

LAPs implement the interface LAPAccess and the first step to pre-process data consists in initializing a LAP; in the current example we will see how to instantiate and use a LAP based on TreeTagger:

```
LAPAccess ttLap = null;
try {
  ttLap = new TreeTaggerEN();
} catch (LAPException e) {
  System.out.println("Unable to initiated TreeTagger LAP: " + e.getMessage());   
  System.exit(1);                   
}
```

Then we need to prepare the input file containing the T/H pairs and output directory. In the example the input file is the English RTE data set that we distribute with as part of the _eop-resources_ file whereas the output directory is the _tmp_ directory: 

```
File f = new File("/home/programs/eop-resources-1.0.2/RTE3-dataset/English_dev.xml");
File outputDir = new File("/tmp/");
```

After that we call the LAP method for file processing. This could take some time givenn that RTE data has contains 800 T/H pairs. Each case, will be first annotated as a CAS, and then it will be serialized into one XMI file.  

```
try {
  ttLap.processRawInputFormat(f, outputDir);
} catch (LAPException e) {
  System.out.println("Failed to process EOP RTE data format: " + e.getMessage());  
  System.exit(1);                                 
}
```

The whole example is reported in Appendix ....



#### Command line interface (CLI)

As usual we can use the standalone Java class, serving as a unique entry point to the EOP main included functionalities, to run the preprocessing.

Go into the EOP-1.0.2 directory, i.e.

```
> cd  ~/Excitement-Open-Platform-1.0.2/target/EOP-1.0.2/
```

and call the Demo class with the needed parameters as reported below, i.e.

```
> java -Djava.ext.dirs=../EOP-1.0.2/ eu.excitementproject.eop.gui.Demo -config
@TODO by Vivi
```

where:
- **MaxEntClassificationEDA_Base+OpenNLP_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **text** is the text.
@TODO by Vivi



## 5. <a name="Annotating by using pre-trained models"></a>Annotating by using pre-trained models


#### Application Program Interface (API)

First we need an instance of an EDA (i.e. TIE EDA) and then we would need to initialize it:

```
EDABasic eda = null;
try {
  eda = new MaxEntClassificationEDA();
  File configFile = new File("/home/programs/eop-resources-1.0.2/configuration-file/MaxEntClassificationEDA_Base+WN+VO_EN.xml");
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
  LAPAccess lap = new TreeTaggerEN();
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

The whole example is reported in Appendix ....



#### Command line interface (CLI)

Another way to run EOP by a command line standalone java class, serving as a unique entry point to the EOP main included functionalities. The class that is located in the gui directory is able to call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA). It is the simplest way to use EOP.

Go into the EOP-1.0.2 directory, i.e.

```
> cd  ~/Excitement-Open-Platform-1.0.2/target/EOP-1.0.2/
```

and call the Demo class with the needed parameters as reported below, i.e.

```
> java -Djava.ext.dirs=../EOP-1.0.2/ eu.excitementproject.eop.gui.Demo -config
@TODO Vivi
```

where:
- **MaxEntClassificationEDA_Base+OpenNLP_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
@TODO by Vivi




## 6. <a name="Training new models"></a>Training new models


#### Application Program Interface (API)

Training also requires the configuration file. We will load a configuration file first:
  
```
CommonConfig config = null;
try {
  File configFile = new File("/home/programs/eop-resources-1.0.2/configuration-file/MaxEntClassificationEDA_Base+WN_EN.xml");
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
  LAPAccess ttLap = new TreeTaggerEN();
  Prepare input file, and output directory.
  File f = new File("/home/programs/eop-resources-1.0.2/RTE3-dataset/English_dev.xml");
  File outputDir = new File("/tmp/training/"); // as written in configuration!
  if (!outputDir.exists()) {
    outputDir.mkdirs();
  }
  ttLap.processRawInputFormat(f, outputDir);
} catch (LAPException e) {
  System.out.println("Training data annotation failed: " + e.getMessage());                         
  System.exit(1);
}
```

Okay, now RTE3 data are all tagged and stored in the trainDir. Let's ask EDA to train itself.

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

#### Command line interface (CLI)

Another way to run EOP by a command line standalone java class, serving as a unique entry point to the EOP main included functionalities. The class that is located in the gui directory is able to call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA). It is the simplest way to use EOP.

Go into the EOP-1.0.2 directory, i.e.

```
> cd  ~/Excitement-Open-Platform-1.0.2/target/EOP-1.0.2/
```

and call the Demo class with the needed parameters as reported below, i.e.

```
> java -Djava.ext.dirs=../EOP-1.0.2/ eu.excitementproject.eop.gui.Demo -config
@TODO by Vivi
```

where:
- **MaxEntClassificationEDA_Base+OpenNLP_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to 
stored. 
@TODO by Vivi




## 7. <a name="Evaluating the results"></a>Evaluating the results


#### Application Program Interface (API)

```
@TODO
```


#### Command line interface (CLI)

Another way to run EOP by a command line standalone java class, serving as a unique entry point to the EOP main included functionalities. The class that is located in the gui directory is able to call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA). It is the simplest way to use EOP.




## 8. <a name="Sharing the results"></a>Sharing the results





## 9. <a name="Appendix A"></a>Appendix A: Code examples

1. [Example: Preprocessing data sets](#Example: Preprocessing data sets)
2. [Example: Annotating by using pre-trained models](#Example: Annotating by using pre-trained models)
3. [Example: Training new models](#Example: Training new models)


### 1. <a name="Example: Preprocessing data sets"></a>Example: Preprocessing data sets

Below we reported a Java code consisting of 4 code fragments. Users should proceed with each fragments. First run each fragment, and follow the code comments to understand what happens there. At the end of each code fragment, there is one small task to be resolved. Try to resolve each. As usual we will use Eclipse to write and run the code. 

1. Create a new Java class with Eclipse and name it as Ex1.
2. Copy the following code into the page of the created class and navigate to Ex1.java > Run As > Java Application to run the code.
3. The class that we have just created uses some functionalities available with the class CASAccessUtilities provided in Appendix A. You need to create add a new class namely CASAccessUtilities into your project e copy the content of the class in Appendix A into the new one.


```
package package org.excitement;

import java.io.File;

import org.apache.log4j.BasicConfigurator;
import org.apache.log4j.Level;
import org.apache.log4j.Logger;
import org.apache.uima.cas.CASException;
import org.apache.uima.jcas.JCas;
import org.uimafit.util.JCasUtil;

//import de.tudarmstadt.ukp.dkpro.core.api.segmentation.type.Lemma;
import de.tudarmstadt.ukp.dkpro.core.api.segmentation.type.Token;
import de.tudarmstadt.ukp.dkpro.core.api.syntax.type.dependency.Dependency;

import eu.excitementproject.eop.lap.LAPAccess;
import eu.excitementproject.eop.lap.LAPException;
import eu.excitementproject.eop.lap.PlatformCASProber;
import eu.excitementproject.eop.lap.dkpro.MaltParserEN;
import eu.excitementproject.eop.lap.dkpro.TreeTaggerEN;

/**
* This heavily commented code introduces the Linguistic Analysis Pipeline
* (LAP) of EXCITEMENT open platform. Check EX1 exercise sheet first, and proceed
* with this example code.
*
* @author Gil
*/
public class Ex1 {

        public static void main(String[] args) {
                
            // init logs
            BasicConfigurator.resetConfiguration();
            BasicConfigurator.configure();
            Logger.getRootLogger().setLevel(Level.WARN);

            // remove comments of the following methods one by one, and
            // run it, and read it.
            // ex1_1();
            // ex1_2();
            // ex1_3();
            // ex1_4();
        }
        
        /**
         * This code introduces LAPAccess.generateSingleTHPairCAS
         * [URL]
         */
        public static void ex1_1() {
                // Each and every LAP in EXCITEMENT Open Platform (EOP)
                // implements the interface LAPAccess.
                // Here, lets use the TreeTagger based LAP.
                LAPAccess aLap = null;
                try {
                        aLap = new TreeTaggerEN();
                } catch (LAPException e)
                {
                        System.out.println("Unable to initiated TreeTagger LAP: " + e.getMessage());                         
                }
                
                // LAPs (all implement LAPAccess) basically support 3 types of common methods.
        
                //// First interface: generateSingleTHPair
                // LAPs can generate a specific data format that can be
                // accepted by EOP Entailment Decision Algorithms (EDAs). This is supported
                // by the LAPAccess.generateSingleTHPairCAS.
                
                JCas aJCas = null;
                try {
                        aJCas = aLap.generateSingleTHPairCAS("This is the Text part.", "The Hypothesis comes here.");
                } catch (LAPException e)
                {
                        System.out.println("Unable to run TreeTagger LAP: " + e.getMessage());                                                 
                }
                
                // All output of LAPs are stored in a data type that is called CAS.
                // This data type is borrowed from Apache UIMA: for the moment, just think
                // of it as a data type that can hold any annotation data. One way to see
                // it is "smarter" version of CONLL format; just much more flexible, and
                // unlike CONLL, this is "im-memory" format.
                
                // Take a look at a CAS figure; to see how it stores data of a T-H pair.
                // Figure URL: http://hltfbk.github.io/Excitement-Open-Platform/specification/spec-1.1.3.html#CAS_example

                // Here, let's briefly check what is stored in this actual aJCas.
                // Say, how it is annotated?
                try {
                        // This command checks CAS data, and checks if it is compatible for the EDAs
                        PlatformCASProber.probeCas(aJCas, System.out);
                        // the following command dumps all annotations to text file.
                        CASAccessUtilities.dumpJCasToTextFile(aJCas, "test_dump1.txt");
                        System.out.println("test_dump1.txt file dumped.");
                } catch (LAPException e)
                {
                        System.out.println("Failed to dump CAS data: " + e.getMessage());                                                 
                }
                // TODO Task1_1 check out this file, in Excitement-Open-Platform/fallschool/test_dump1.txt         
                
                System.out.println("method ex1_1() finished");
        }
        
        /**
         * This code introduces LAPAccess.processRawInputFormat
         */
        public static void ex1_2()
        {
                // LAPs also support file based mass pre-processing.
                // As an example let's process RTE3 English data with TreeTagger LAP.

                // Initialize an LAP, here it's TreeTagger
                LAPAccess ttLap = null;
                try {
                        ttLap = new TreeTaggerEN();
                } catch (LAPException e)
                {
                        System.out.println("Unable to initiated TreeTagger LAP: " + e.getMessage());                         
                }
                
                // Prepare input file, and output directory.
                File f = new File("./src/main/resources/RTE3-dataset/English_dev.xml");
                File outputDir = new File("./target/");
                
                // Call LAP method for file processing.
                // This takes some time. RTE data has 800 cases in it.
                // Each case, will be first annotated as a CAS, and then it will be
                // serialized into one XMI file.
                try {
                        ttLap.processRawInputFormat(f, outputDir);
                } catch (LAPException e)
                {
                        System.out.println("Failed to process EOP RTE data format: " + e.getMessage());                                                 
                }
        
                // TODO Task1_2: now all RTE3 training data is annotated and stored in
                // output dir ( Excitement-Open-Platform/fallschool/target/ )
                // a. Check the files are really there.
                // b. Open up one XMI file to get impression that how the CAS content is
                // stored into XML-based file.
                System.out.println("method ex1_2() finished");
        }
        
        /**
         * This code introduces LAPAccess.addAnnotationOn
         */
        public static void ex1_3()
        {
                // Previous two methods generates "Pair data stored in CAS" (or XMI file)
                // , including Entailment Pair annotation, and so on
                
                // But what if, if you simply wants to annotate a sentence, or something
                // like that. E.g. no Entailment pair, just a single text document
                // annotation.
                
                // All LAP has addAnnotationOn() method is there to give you this
                // capability.
                // The following code shows you how you can do that.
                
                // first, prepare Malt parser based LAP
                LAPAccess malt = null;
                try {
                        malt = new MaltParserEN();
                } catch (LAPException e)
                {
                        System.out.println("Unable to initiated MaltParser (with TreeTagger) LAP: " + e.getMessage());                         
                }
                
                // and let's annotate something.
                try {
                        // get one empty CAS.
                        JCas aJCas = CASAccessUtilities.createNewJCas();
                        
                        // Before asking LAP to process, you have to set at least two things.
                        // One is language, and the other is document itself.
                        aJCas.setDocumentLanguage("EN"); // ISO 639-1 language code.
                        String doc = "This is a document. You can pass an arbitary document to CAS and let LAP work on it.";
                        aJCas.setDocumentText(doc);
                        malt.addAnnotationOn(aJCas);
                } catch (LAPException e)
                {
                        System.out.println("Failed to process EOP RTE data format: " + e.getMessage());                                                 
                }
                
                // Malt parser annotates the given aJCas document text.
                // But here, there is no Pair, no TEXTVIEW, or HYPOTHESISVIEW.
                
                // TODO Task1_3 Dump this result of malt parser result to a textfile.
                // Check how the CAS stores dependency parser result.
                // (use CASAccessUtilities.dumpJCasToTextFile())
        }
        
        /**
         * This code introduces how you can iterate over added annotations
         * within a JCas.
         */
        public static void ex1_4()
        {
                // So far, so good. But how can we access annotation results
                // stored in a JCas? You can iterate them, like the followings.

                // First, prepare LAP and process a T-H pair.
                LAPAccess malt = null;
                JCas aJCas = null;
                try {
                        malt = new MaltParserEN();
                        aJCas = malt.generateSingleTHPairCAS("We thought that there were many cats in this garden.", "But there was only one cat, among all the gardens in the city.");
                } catch (LAPException e)
                {
                        System.out.println("Unable to initiated MaltParser (with TreeTagger) LAP: " + e.getMessage());                         
                }
                
                // aJCas has now T-H pair.
                // Here, let's iterate over the Tokens on Text side.
                try {
                        JCas textView = aJCas.getView("TextView");
                        System.out.println("Listing tokens of TextView.");
                        for (Token tok : JCasUtil.select(textView, Token.class))
                        {
                                String s = tok.getCoveredText(); // .getCoveredText() let you check the text on the document that this annotation is attached to.
                                int begin = tok.getBegin();
                                int end = tok.getEnd();
                                System.out.println(begin + "-" + end + " " + s);                 
                        }
                } catch (CASException e)
                {
                        System.out.println("Exception while accesing TextView of CAS: " + e.getMessage());                                                 
                }

                // And here, let's iterate over the dependency edges on the Hypothesis side.
                try {
                        JCas hypothesisView = aJCas.getView("HypothesisView");
                        for (Dependency dep : JCasUtil.select(hypothesisView, Dependency.class)) {

                                // One Dependency annotation holds the information for a dependency edge.
                                // Basically, 3 things;
                                // It holds "Governor (points to a Token)", "Dependent (also to a Token)",
                                // and relationship between them (as a string)
                                Token dependent = dep.getDependent();
                                Token governor = dep.getGovernor();
                                String dTypeStr = dep.getDependencyType();

                                // lets print them with full token information (lemma, pos, loc)
                                // info for the dependent ...
                                int dBegin = dependent.getBegin();
                                int dEnd = dependent.getEnd();
                                String dTokenStr = dependent.getCoveredText();
                                String dLemmaStr = dependent.getLemma().getValue();
                                String dPosStr = dependent.getPos().getPosValue();

                                // info for the governor ...
                                int gBegin = governor.getBegin();
                                int gEnd = governor.getEnd();
                                String gTokenStr = governor.getCoveredText();
                                String gLemmaStr = governor.getLemma().getValue();
                                String gPosStr = governor.getPos().getPosValue();

                                // and finally print the edge with full info
                                System.out.println(dBegin + "-" + dEnd + " " + dTokenStr + "/" + dLemmaStr + "/" + dPosStr);
                                System.out.println("\t ---"+ dTypeStr + " --> ");
                                System.out.println("\t " + gBegin + "-" + gEnd + " " + gTokenStr + "/" + gLemmaStr + "/" + gPosStr);
                                }
                } catch (CASException e)
                {
                        System.out.println("Exception while accesing HypothesisView of CAS: " + e.getMessage());                                                 
                }                

                // TODO [Optional Task] Task 1_4
                // ( This is an optional task: you can skip without affecting later exercise)
                //
                // Try to print out the above T-H pair as two bags of lemmas.
                //
                // You can iterate over Lemma type (you will need to import Lemma class),
                // or, you can iterate over Tokens, and use Token.getLemma() to fetch Lemmas.         
                // Then, you can access Lemma value, by calling Lemma.getValue();
                
                System.out.println("ex1_4() method finished");
                
        }
}
```


### 2. <a name="Example: Annotating by using pre-trained models"></a>Example: Annotating by using pre-trained models

1. Create a new Java class with Eclipse and name it as Ex2.
2. Copy the following code into the page of the created class and navigate to Ex2.java > Run As > Java Application to run the code.

**Java code:**
```
package package org.excitement;

import java.io.File;

import org.apache.log4j.BasicConfigurator;
import org.apache.log4j.Level;
import org.apache.log4j.Logger;
import org.apache.uima.jcas.JCas;

import eu.excitementproject.eop.common.DecisionLabel;
import eu.excitementproject.eop.common.EDABasic;
import eu.excitementproject.eop.common.EDAException;
import eu.excitementproject.eop.common.TEDecision;
import eu.excitementproject.eop.common.configuration.CommonConfig;
import eu.excitementproject.eop.common.exception.ComponentException;
import eu.excitementproject.eop.common.exception.ConfigurationException;
import eu.excitementproject.eop.core.ImplCommonConfig;
import eu.excitementproject.eop.core.MaxEntClassificationEDA;
import eu.excitementproject.eop.lap.LAPAccess;
import eu.excitementproject.eop.lap.LAPException;
//import eu.excitementproject.eop.lap.dkpro.MaltParserEN;
import eu.excitementproject.eop.lap.dkpro.TreeTaggerEN;

/**
* This example code shows how you can initiate and use an EDA to annotate entailment
* relations by using a pre-trained model.
*
* @author Gil
*
*/

public class Ex2 {

        public static void main(String[] args) {

            // init logs
            BasicConfigurator.resetConfiguration();
            BasicConfigurator.configure();
            Logger.getRootLogger().setLevel(Level.INFO);

            // read and each of the code sections, one by one.
            
        ex2_1(); // initialize() and process() of EDA
        
        }
        
        /**
         * This method shows initializing an EDA with one existing (already trained) model.
         */
        public static void ex2_1() {
            // All EDAs are implementing EDABasic interface. Here, we will visit
            // "process mode" of an EDA.
            
                ///////
                /// Step #1: initialize an EDA
                ///////
            // First we need an instance of an EDA. We will use a TIE instance.
                // (MaxEntClassificationEDA)
                @SuppressWarnings("rawtypes") // why this? will be explained later.
                EDABasic eda = null;
                try {
                        eda = new MaxEntClassificationEDA();
                        // To start "process mode" we need to initialize the EDA.
                        // We have two TIE configuration in /src/main/resource/config/
                        // let's use "lexical one": MaxEntClassificationEDA_Base+WN+VO_EN.xml
                        File configFile = new File("src/main/resources/config/MaxEntClassificationEDA_Base+WN+VO_EN.xml");

                        CommonConfig config = new ImplCommonConfig(configFile);
                        eda.initialize(config);
                }
                catch (EDAException e)
                {
                        System.out.println("Failed to init the EDA: "+ e.getMessage());
                        System.exit(1);
                }
                catch (ConfigurationException e)
                {
                        System.out.println("Failed to init the EDA: "+ e.getMessage());
                        System.exit(1); 
                }
                catch (ComponentException e)
                {
                        System.out.println("Failed to init the EDA: "+ e.getMessage());
                        System.exit(1);
                }    
                
                // TODO Task ex2_1_a: Take a look at the configuration file.
                // ( XML file that holds the above configuration. src/main/resources/MaxEntClassificationEDA_Base+WN+VO_EN.xml)
                //
                // It is TIE configuration with lexical features (without parse trees),
                // and the configuration uses WordNet and VerbOcean.
                // First note the "model path", since we load already existing model.
                // /fallshool/ code already holds that model in the given path.
                //
                // Note that there are two file paths (for WordNet and VerbOcean), and
                // One model path. When you install EOP on your own computer, you probably
                // need to update those paths.
                // (Note that /eop-resources-1.0.2/ can be downloaded from project webpage,
                // as described in Ex0 exercise sheet)
                
                // Full list of configurations and model files can be found in
                // /Excitement-Open-Platform/core/src/main/resources/configuration-files
                // and
                // /Excitement-Open-Platform/core/src/main/resources/model
                
                ///////
                /// Step #2: call process(), and check the result.
                ///////
                
                // Okay. now the EDA is ready. Let's prepare one T-H pair and use it.
            // simple Text and Hypothesis.
                // Note that (as written in the configuration file), current configuration
                // needs TreeTaggerEN Annotations
        String text = "The sale was made to pay Yukos' US$ 27.5 billion tax bill, Yuganskneftegaz was originally sold for US$ 9.4 billion to a little known company Baikalfinansgroup which was later bought by the Russian state-owned oil company Rosneft.";
        String hypothesis = "Baikalfinansgroup was sold to Rosneft.";
        
        JCas thPair = null;
        try {
                LAPAccess lap = new TreeTaggerEN();
                thPair = lap.generateSingleTHPairCAS(text, hypothesis); // ask it to process this T-H.
        } catch (LAPException e)
        {
                System.err.print("LAP annotation failed:" + e.getMessage());
                System.exit(1);
        }
        
        // Now the pair is ready in the CAS. call process() method to get
        // Entailment decision.
        
        // Entailment decisions are represented with "TEDecision"
        // class.
        TEDecision decision = null;
        try {
                decision = eda.process(thPair);
        } catch (EDAException e)
        {
                System.err.print("EDA reported exception" + e.getMessage());
                System.exit(1);
        }
        catch (ComponentException e)
        {
                System.err.print("EDA reported exception" + e.getMessage());
                System.exit(1);
        }
        
        // And let's look at the result.
        DecisionLabel r = decision.getDecision();
        System.out.println("The result is: " + r.toString());
        
        
        // and you can call process() multiple times as much as you like.
        // ...
        // once all is done, we can call this.
        eda.shutdown();
        
        // TODO Task ex2_1_b
        // Try to ask some more T-H pairs from RTE3 English data.
        // You can find the RTE3 data in /fallschool/src/main/resources/RTE3-dataset
        // Just randomly pick a few pairs from the data, type them in the code of this
        // file (as String t = "xxx", String h = "yyy), and annotate them with the lap,
        // get JCas data, and call EDA process() to get the result.
         
        }
        
}
```


### 3. <a name="Example: Training new models"></a>Example: Training new models

1. Create a new Java class with Eclipse and name it as Ex3.
2. Copy the following code into the page of the created class and navigate to Ex3.java > Run As > Java Application to run the code.

**Java code:**
```
package package org.excitement;

import java.io.File;

import org.apache.log4j.BasicConfigurator;
import org.apache.log4j.Level;
import org.apache.log4j.Logger;
import org.apache.uima.jcas.JCas;

import eu.excitementproject.eop.common.DecisionLabel;
import eu.excitementproject.eop.common.EDABasic;
import eu.excitementproject.eop.common.EDAException;
import eu.excitementproject.eop.common.TEDecision;
import eu.excitementproject.eop.common.configuration.CommonConfig;
import eu.excitementproject.eop.common.exception.ComponentException;
import eu.excitementproject.eop.common.exception.ConfigurationException;
import eu.excitementproject.eop.core.ImplCommonConfig;
import eu.excitementproject.eop.core.MaxEntClassificationEDA;
import eu.excitementproject.eop.lap.LAPAccess;
import eu.excitementproject.eop.lap.LAPException;
//import eu.excitementproject.eop.lap.dkpro.MaltParserEN;
import eu.excitementproject.eop.lap.dkpro.TreeTaggerEN;

/**
* This example code shows how you can train a new model on a new data set.
*
* @author Gil
*
*/

public class Ex3 {

        public static void main(String[] args) {

            // init logs
            BasicConfigurator.resetConfiguration();
            BasicConfigurator.configure();
            Logger.getRootLogger().setLevel(Level.INFO);

            // read and each of the code sections, one by one.
            
            ex3_1(); // start_training() of EDA
        }
        
        /**
         * This method shows how to train a EDA, with a given configuration & training data.
         *
         * The example training process takes a fair amount of time.
         * (around 10-15 minutes).
         * It is recommended to read / follow the code first to its end,
         * before actually running it.
         */
        public static void ex3_1()
        {
                // The other mode of the EDA is training mode. Let's check how this is done
                // with one training example.
                
                // Training also requires the configuration file.
                // We will load a configuration file first.                 
                CommonConfig config = null;
                try {
                        // the configuration uses only WordNet (no VerbOcean)
                        File configFile = new File("src/main/resources/config/MaxEntClassificationEDA_Base+WN_EN.xml");
                        config = new ImplCommonConfig(configFile);
                }
                catch (ConfigurationException e)
                {
                        System.out.println("Failed to read configuration file: "+ e.getMessage());
                        System.exit(1);
                }
                
                // TODO task ex3_1_a
                // Check the above configuration XML file by opening and reading it.
                // Check the following values under the section
                // "eu.excitementproject.eop.core.MaxEntClassificationEDA" (last section).
                //                 modelFile: the new model will be generated here.
                // trainDir: the configuration expects here pre-processed RTE training data as a set of XMI Files.
                // Where the new model will be generated? Where the configuration
                // expects to read pre-processed training data?
                // Also check the first section:
                // What LAP it requires? (top section, "activatedLAP")
                
                        // WARNING: each EDA has different procedures for Training.
                        // So other EDAs like BIUTEE might expect different parameters
                        // for training. One needs to consult EDA-specific documentations
                        // to check this.
                
                // Before calling start_training() we have to provide
                // pre-processed training data. This EDA will train itself with
                // the provided data that is pointed by trainDir.
                                        
                try {
                        LAPAccess ttLap = new TreeTaggerEN();
                        // Prepare input file, and output directory.
                        File f = new File("./src/main/resources/RTE3-dataset/English_dev.xml");
                        File outputDir = new File("./target/training/"); // as written in configuration!
                        if (!outputDir.exists())
                        {
                                outputDir.mkdirs();
                        }
                        ttLap.processRawInputFormat(f, outputDir);
                } catch (LAPException e)
                {
                        System.out.println("Training data annotation failed: " + e.getMessage());                         
                        System.exit(1);
                }
                        
                // Okay, now RTE3 data are all tagged and stored in the
                // trainDir. Let's ask EDA to train itself.
                try {
                        @SuppressWarnings("rawtypes")
                        EDABasic eda = null;
                        eda = new MaxEntClassificationEDA();
                        eda.startTraining(config); // This *MAY* take a some time.
         }
                catch (EDAException e)
                {
                        System.out.println("Failed to do the training: "+ e.getMessage());
                        System.exit(1);
                }   
                catch (ConfigurationException e)
                {
                        System.out.println("Failed to do the training: "+ e.getMessage());
                        System.exit(1);
                }   
                catch (ComponentException e)
                {
                        System.out.println("Failed to do the training: "+ e.getMessage());
                        System.exit(1);
                }   

                System.out.print("Training completed.");
                
                // TODO task ex3_1_b
                // Go to "modelFile" path and check that the newly trained model
                // has been generated.
                
                // TODO task ex3_1_c
                // modify ex3_1 to use this configuration and its newly trained model.
                // Check it actually works.
        
                // TODO [OPTIONAL] task ex3_1_d
                // (You can skip optional tasks without affecting the final mini project)
                //
                // The best configuration known for current EOP-TIE EDA is
                // "MaxEntClassificationEDA_Base+WN+VO+TP+TPPos+TS_EN.xml"
                // Try to train a model based on this configuration.
                // You can find the configuration in Excitement-Open-Platform/config/
                //
                // You have to edit the configuration to update file paths,
                // output dir, etc.
                // you also need to provide the proper LAP pre-processing.
        }                
}
```



## 10. <a name="Appendix B"></a>Appendix B: Additional code

1. [CASAccessUtilities.java](#CASAccessUtilities.java)
2. [build.xml](#build.xml)

<a name="CASAccessUtilities.java"></a>**CASAccessUtilities.java**
```
import static org.uimafit.factory.AnalysisEngineFactory.createPrimitiveDescription;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;

import org.apache.uima.UIMAFramework;
import org.apache.uima.analysis_engine.AnalysisEngine;
import org.apache.uima.analysis_engine.AnalysisEngineDescription;
import org.apache.uima.analysis_engine.AnalysisEngineProcessException;
import org.apache.uima.cas.impl.XmiCasDeserializer;
import org.apache.uima.cas.impl.XmiCasSerializer;
import org.apache.uima.jcas.JCas;
import org.apache.uima.resource.ResourceInitializationException;
import org.apache.uima.resource.ResourceSpecifier;
import org.apache.uima.util.InvalidXMLException;
import org.apache.uima.util.XMLInputSource;
import org.apache.uima.util.XMLSerializer;
import org.uimafit.component.xwriter.CASDumpWriter;
import org.uimafit.factory.AggregateBuilder;
import org.xml.sax.SAXException;

import eu.excitementproject.eop.lap.LAPException;

/**
* This class holds some static methods that helps you to access JCas
* data structure that holds LAP output (Linguistic annotations)
*
* @author Tae-Gil Noh
*
*/
public final class CASAccessUtilities {
        
        /**
         * This method creates an empty JCas that can hold any type that is
         * recognized in Excitement Open Platform.
         *
         * @return JCas an empty, newly created JCas object.
         */
        public static JCas createNewJCas() throws LAPException
        {
                JCas a = null;
                AnalysisEngine typeAE = null;
                try {
                InputStream s = CASAccessUtilities.class.getResourceAsStream("/desc/DummyAE.xml"); // This AE does nothing, but holding all types.
                XMLInputSource in = new XMLInputSource(s, null);
                ResourceSpecifier specifier = UIMAFramework.getXMLParser().parseResourceSpecifier(in);        
                typeAE = UIMAFramework.produceAnalysisEngine(specifier);
                }
                catch (InvalidXMLException e)
                {
                throw new LAPException("AE descriptor is not a valid XML", e);        
                }
                catch (ResourceInitializationException e)
                {
                throw new LAPException("Unable to initialize the AE", e);
                }        

                try {
                a = typeAE.newJCas();
                }
                catch (ResourceInitializationException e)
                {
                throw new LAPException("Unable to create new JCas", e);
                }
                return a;
        }

        /**
         * This utility method dumps the content of CAS for human readers.
         * It dumps the content of the given aJCas into a new text file with fileName.
         * If a file exists, it will be overwritten.
         *
         * @param aJCas CAS to be dumped into a file
         * @param fileName the new text file that will holds the content for human readers.
         * @throws LAPException
         */
        public static void dumpJCasToTextFile(JCas aJCas, String fileName) throws LAPException
        {
                try {
                        AnalysisEngineDescription cc = createPrimitiveDescription(
                                        CASDumpWriter.class,
                                        CASDumpWriter.PARAM_OUTPUT_FILE, fileName);
                        AggregateBuilder builder = new AggregateBuilder();
                        builder.add(cc);
                        AnalysisEngine dumper = builder.createAggregate();
                        dumper.process(aJCas);
                }
                catch (ResourceInitializationException e)
                {
                        throw new LAPException("Unable to initialize CASDumpWriter AE");
                }
                catch (AnalysisEngineProcessException e)
                {
                        throw new LAPException("CASDumpWriter returned an Exception.");
                }
        }
        /**
         * This static method serializes the given JCAS into an XMI file.
         *
         * @param JCas aJCas: the JCas to be serialized
         * @param File f: file path, where XMI file will be written
         */
        static public void serializeJCasToXmi(JCas aJCas, File f) throws LAPException
        {
                // Serializing formula.
                try {
                        FileOutputStream out;
                        out = new FileOutputStream(f);
                        XmiCasSerializer ser = new XmiCasSerializer(aJCas.getTypeSystem());
                        XMLSerializer xmlSer = new XMLSerializer(out, false);
                        ser.serialize(aJCas.getCas(), xmlSer.getContentHandler());
                        out.close();
                }
                catch (FileNotFoundException e)
                {
                        throw new LAPException("Unable to open the file for the serialization", e);
                }
                catch(IOException e)
                {
                        throw new LAPException("IOException while closing the serialization file ", e);
                }
                catch(SAXException e)
                {
                        throw new LAPException("Failed in generating XML for the serialization", e);
                }
        }
        
        /**
         * This static method loads a serialized XMI file and fill up the JCAS.
         * Note that this method will first clear (by calling .reset()) the given CAS, and will fill it with given File, assuming the File is an XMI-zed CAS. If not, it will raise an exception.
         *
         * @param aJCas The CAS container, that will be cleaned and filled by the data on the XMI file.
         * @param f the XMI file that holds previously serialized CAS data.
         */
        static public void deserializeFromXmi(JCas aJCas, File f) throws LAPException
        {
                aJCas.reset();
                // if (!f.canRead())
                // {
                // throw new LAPException("Unable to open the file for deserialization" + f.toString());
                // }

                try {
                        FileInputStream inputStream = new FileInputStream(f);
                        XmiCasDeserializer.deserialize(inputStream, aJCas.getCas());
                        inputStream.close();
                }
                catch(FileNotFoundException e)
                {
                        throw new LAPException("Unable to open file for deserialization", e);
                }
                catch(IOException e)
                {
                        throw new LAPException("IOException happenes while accessing XMI file",e);
                }
                catch(SAXException e)
                {
                        throw new LAPException("XML parsing failed while reading XMI file", e);
                }
        }        
        
}
```

<a name="build.xml"></a>**build.xml**
```
<!--
Copyright 2010
Ubiquitous Knowledge Processing (UKP) Lab
Technische Universität Darmstadt
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->
<project basedir="../.." default="separate-jars">
        <import>
                <url url="http://dkpro-core-asl.googlecode.com/svn/built-ant-macros/tags/0.4.0/ant-macros.xml"/>
        </import>
        
        <target name="local-maven">
                <property name="install-artifact-enable" value="true"/>
                <antcall target="separate-jars"/>
        </target>
        
        <target name="separate-jars">
                <property name="outputDir" value="target/model-staging/de/tudarmstadt/ukp/dkpro/core/treetagger"/>
                <!--
                 - antcall runs the target in a new project. For the "version.XX" properties to be
                 - visible to the model-lang-jar macro, we have to run the "install-all" target and the
                 - macros in the same project. Thus we set the outputDir here and then defer the rest
                 - to the new project scope.
                 -->
                <antcall target="separate-jars-internal"/>
        </target>

        <target name="separate-jars-internal" depends="install-all">
                <clean-pom/>
                <generate-pom groupId="de.tudarmstadt.ukp.dkpro.core"
                        artifactId="de.tudarmstadt.ukp.dkpro.core.treetagger-bin" version="${version.bin}"/>
                <jar destfile="target/treetagger-bin-${version.bin}.jar" compress="true">
                        <fileset dir="target/model-staging">
                                <include name="META-INF/**/*"/>
                                <include name="**/bin/**/*"/>
                        </fileset>
                </jar>
                
                <install-artifact file="target/treetagger-bin-${version.bin}.jar"
                        groupId="de.tudarmstadt.ukp.dkpro.core" artifactId="de.tudarmstadt.ukp.dkpro.core.treetagger-bin"
                        version="${version.bin}"/>
                
                <clean-pom/>
                
                <model-lang-jar language="bg"/>
                <model-lang-jar language="de"/>
                <model-lang-jar language="en"/>
                <model-lang-jar language="es"/>
                <model-lang-jar language="et"/>
                <model-lang-jar language="fr"/>
                <!-- model-lang-jar language="gr"/ -->
                <model-lang-jar language="gz"/>
                <model-lang-jar language="it"/>
                <model-lang-jar language="la"/>
                <model-lang-jar language="nl"/>
                <model-lang-jar language="pt"/>
                <model-lang-jar language="ru"/>
                <model-lang-jar language="sl"/>
                <model-lang-jar language="sw"/>
                <model-lang-jar language="zh"/>
                
                <antcall target="jar-notice"/>
        </target>
        
        <target name="jar">
                <property name="outputDir" value="target/model-staging/de/tudarmstadt/ukp/dkpro/core/treetagger"/>
                <antcall target="install-all"/>
                <jar basedir="target/model-staging" destfile="target/model-staging.jar" compress="true"/>
                <antcall target="jar-notice"/>
        </target>

        <target name="jar-notice">
                <echo>================================</echo>
                <echo>== IMPORTANT LICENSE REMINDER ==</echo>
                <echo>================================</echo>
                <echo> </echo>
                <echo>JARs containing the TreeTagger binaries and models have been generated in:</echo>
                <echo> ${outputDir}.</echo>
                <echo> </echo>
                <echo>YOU MAY NOT REDISTRIBUTE THESE JARS WITHOUT THE EXPLICIT PERMISSION</echo>
                <echo> </echo>
                <echo>from HELMUT SCHMID at the Institute for Computational Linguistics of the</echo>
                <echo>University of Stuttgart and/or by the ORIGINAL CREATORS OF THE MODEL FILES.</echo>
                <echo> </echo>
                <echo>For Maven users:</echo>
                <echo> </echo>
                <echo>Use the build target "local-maven" (ant local-maven) to automatically install</echo>
                <echo>the jars into your local Maven repository at ~/.m2/repository.</echo>
                <echo> </echo>
                <echo>If you choose to upload these JARs to a PRIVATE repository or install them in</echo>
                <echo>your local repository manually, use the following groupId and artifactId scheme:</echo>
                <echo> </echo>
                <echo> groupId: de.tudarmstadt.ukp.dkpro.core</echo>
                <echo> artifactId: de.tudarmstadt.ukp.dkpro.core.treetagger-(bin|model-&lt;lang&gt;)</echo>
                <echo> version: &lt;use the timestamp encoded in the JAR file name&gt;</echo>
                <echo> </echo>
                <echo> Example:</echo>
                <echo> </echo>
                <echo> groupId: de.tudarmstadt.ukp.dkpro.core</echo>
                <echo> artifactId: de.tudarmstadt.ukp.dkpro.core.treetagger-model-en</echo>
                <echo> version: 20101115.0</echo>
                <echo> </echo>
                <echo>If you have done that, you may enable the Maven profile "use-proprietary-resources"</echo>
                <echo>to enable additional test cases when building the DKPro TreeTagger Integration.</echo>
                <echo> </echo>
                <echo>AGAIN REMEMBER THAT YOU MAY NOT REDISTRIBUTE THESE JARS - Thanks.</echo>
        </target>

        <target name="install">
                <property name="outputDir" value="target/treetagger"/>
                <antcall target="install-all"/>
        </target>

        <target name="install-all" depends="install-executables, install-all-models"/>
        
        <target name="check-license">
                <!-- CHECK LICENSE AGREEMENT -->
                        
                <echo>Before I can proceed downloading TreeTagger, you have to read and agree to the</echo>
                <echo>TreeTagger license agreement. I am trying to download the latest version of the</echo>
                <echo>agreement from the TreeTagger homepage.</echo>
                <echo/>
                <tempfile property="treetagger.license.tempfile" deleteonexit="true"/>
                <get src="http://www.ims.uni-stuttgart.de/~schmid/Tagger-Licence" dest="${treetagger.license.tempfile}"/>
                <loadfile property="treetagger.license.text" srcfile="${treetagger.license.tempfile}"/>
                <echo>${treetagger.license.text}</echo>
                <input message="Do you agree to respect the TreeTagger license agreement? (y/n)"
                        validargs="y,n"
                        addProperty="treetagger.license.ok"/>
                <condition property="do.abort.on.treetagger.license">
                        <equals arg1="n" arg2="${treetagger.license.ok}"/>
                </condition>
                <fail if="do.abort.on.treetagger.license">License agreement not accepted. ABORTING.</fail>
        </target>
        
        <target name="install-executables" depends="check-license">
                <property name="version.bin" value="20130228.0"/>
                        
                <fail unless="outputDir">No output directory set.</fail>
                <mkdir dir="${outputDir}/bin"/>
                <get src="http://www.ims.uni-stuttgart.de/~schmid/Tagger-Licence" dest="${outputDir}/bin/LICENSE.txt"/>
                
                <!--
                 - Helmut Schmid seems to have a habit of releasing new versions of TreeTagger without
                 - updating the version number of maintaining any kind of changes file. Thus we record
                 - here at which dates we notice that files change. We have also observed that treetagger
                 - produces different output on different platforms even when using the same model file
                 - and supposedly the same version of the package (e.g. 3.2).
                 -->
                <!-- FILE: tree-tagger-MacOSX-3.2-intel.tar.gz - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-19 | 2012-04-25 | 076c8002337b89a9a8581aae81d5d481
                 - 2012-04-25 | now | a47bac91b5f373c5ba8703faa5ec7dd7 : buffer flush after 10 lines with -prob
                 -->
                <install-executable-file-tar url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-MacOSX-3.2-intel.tar.gz"
                        platform="osx-x86_64" file="tree-tagger" md5="a47bac91b5f373c5ba8703faa5ec7dd7"/>
                <install-executable-file-tar url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-MacOSX-3.2-intel.tar.gz"
                        platform="osx-x86_32" file="tree-tagger" md5="a47bac91b5f373c5ba8703faa5ec7dd7"/>
                
                <!-- FILE: tree-tagger-MacOSX-3.2.tar.gz - - - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-19 | now | 63560dcb3a5932bc5ae0e9aab8f48e42
                 -->
                <install-executable-file-tar url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-MacOSX-3.2.tar.gz"
                        platform="osx-ppc" file="tree-tagger" md5="63560dcb3a5932bc5ae0e9aab8f48e42"/>
                
                <!-- FILE: tree-tagger-linux-3.2-64bit.tar.gz - - - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2012-08-03 | 2012-09-12 | 1bab69906368061d6e7c7466abdeb643 : build can now be 32 bit or 64 bit
                 - 2012-09-12 | 2013-02-28 | 4b6459574b6b334a090399b76dbc2cdb
                 - 2013-02-28 | now | 3c8433d34cc2430197f8ed7b9e220b9c : only 64 bit build
                 -->
                <install-executable-file-tar url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-linux-3.2.tar.gz"
                        platform="linux-x86_64" file="tree-tagger" md5="df6b174f31282def9445fc9148a8053a"/>

                <!-- FILE: tree-tagger-linux-3.2.tar.gz - - - - - - - - - - - - - - - - - - - - - - - - - -
                 - xxxx-xx-xx | 2010-11-19 | 293ecb477a9f3993206674d68e81b792 (contains dynamically linked binary)
                 - 2010-11-19 | 2012-02-06 | 3f1d752b0f8c5ad2667346caafaaa5e7 (statically linked binary again)
                 - 2012-02-06 | 2012-04-18 | 6599b70197be926a26a4966e34f1cad5 (ELF 32-bit LSB executable, Intel 80386, version 1 (GNU/Linux), statically linked, for GNU/Linux 2.6.32, stripped)
                 - 2012-04-18 | 2012-08-03 | 45bfecd9daac30a4c05c40d03ed1f6f9 : buffer flush after 10 lines with -prob
                 - 2012-08-03 | 2013-02-02 | 33c2b37803114ec68f36733b1f8b1702 : build can now be 32 bit or 64 bit
                 - 2013-02-28 | now | 32-bit version is no longer available!
                <install-executable-file-tar url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-linux-3.2.tar.gz"
                        platform="linux-x86_32" file="tree-tagger" md5="33c2b37803114ec68f36733b1f8b1702"/>
                 -->
                
                <!-- FILE: tree-tagger-3.2.tar.gz - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-19 | 2012-02-06 | 4a58ee2a4177cc4e9bfaead8cec6430d
                 - 2012-02-06 | now | bcebb9b9745e2ac12c5226a032b8bfb4 (ELF 32-bit MSB executable, SPARC, version 1 (SYSV), dynamically linked (uses shared libs), stripped)
                 -->
                <install-executable-file-tar url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-3.2.tar.gz"
                        platform="solaris-sparc" file="tree-tagger" md5="bcebb9b9745e2ac12c5226a032b8bfb4"/>
                        
                <!-- FILE: tree-tagger-windows-3.2.zip - - - - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-19 | 2012-04-25 | 72a5489fe197b0173ea476e2224a6ad6
                 - 2012-04-25 | now | c88d7fe1aa63bebaccfa019c222f54ea : buffer flush after 10 lines with -prob
                 -->
                <install-executable-file-zip url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-windows-3.2.zip"
                        platform="windows-x86_32" file="tree-tagger.exe" md5="c88d7fe1aa63bebaccfa019c222f54ea"/>
                <install-executable-file-zip url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/tree-tagger-windows-3.2.zip"
                        platform="windows-x86_64" file="tree-tagger.exe" md5="c88d7fe1aa63bebaccfa019c222f54ea"/>
        </target>
        
        <target name="install-all-models" depends="et, la, gr, de, en, nl, bg, fr, it, ru, sw, es, pt, gz, zh, sl"/>
        
        <!--
        - Little Endian - x86 (Linux, Windows, Mac-Intel)
        - Big Endian - PowerPC (Sparc-Solaris, Mac-PowerPC)
        -
        - A word on versioning:
        -
        - The models should use the date of the latest model in the bundle as version and append a two
        - digit disambiguator in case two JARs must be released at the same day. The date of the files
        - can usually be seen on the FTP server. Some models still use the date they were first added
        - to this file as version. For these, that scheme should be maintained until the version on the
        - FTP server is newer than the date added.
        -->
        <target name="en">
                <property name="version.en" value="20111109.0"/>
                
                <!-- FILE: english-par-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-10-31 | now | 6037a03deda962b8938b7b243d0c902d
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/english-par-3.2.bin.gz"
                    type="tagger" endianness="big-endian" language="en" encoding="ISO-8859-1" tagset="ptb"
                    md5="6037a03deda962b8938b7b243d0c902d"/>

                <!-- FILE: english-chunker-par-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2009-08-24 | now | e751e720200feff98c611819f95e0f5e
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/english-chunker-par-3.2.bin.gz"
                    type="chunker" endianness="big-endian" language="en" encoding="ISO-8859-1" tagset="tt"
                    md5="e751e720200feff98c611819f95e0f5e"/>

                <!-- FILE: english-par-linux-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-11-09 | now | c64968dfed3f74d17b63987ff7421151
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/english-par-linux-3.2.bin.gz"
                    type="tagger" endianness="little-endian" language="en" encoding="ISO-8859-1" tagset="ptb"
                    md5="c64968dfed3f74d17b63987ff7421151"/>

                <!-- FILE: english-par-linux-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2009-08-24 | now | 981df5901588a016ade69108d4421531
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/english-chunker-par-linux-3.2.bin.gz"
                    type="chunker" endianness="little-endian" language="en" encoding="ISO-8859-1" tagset="tt"
                    md5="981df5901588a016ade69108d4421531"/>
        </target>

        <target name="de">
                <property name="version.de" value="20121207.0"/>
                
                <!-- FILE: german-par-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-02-09 | now | 6618dd26e4974193ae50fbed0888666a
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/german-par-3.2.bin.gz"
                    type="tagger" endianness="big-endian" language="de" encoding="ISO-8859-1" tagset="stts"
                    md5="6618dd26e4974193ae50fbed0888666a"/>

                <!-- FILE: german-chunker-par-3.1.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2008-06-02 | now | 2a07ffa062165557ea99f4fcdf4303a9
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/german-chunker-par-3.1.bin.gz"
                    type="chunker" endianness="big-endian" language="de" encoding="ISO-8859-1" tagset="tt"
                    md5="2a07ffa062165557ea99f4fcdf4303a9"/>
                
                <!-- FILE: german-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - | 2012-02-13 | acbfeaafdcfcc07cbb1e9c396757934c
                 - 2012-02-13 | 2012-03-15 | 45afdcdabfffc69995523748cd42bf81
                 - 2012-03-15 | 2012-12-07 | 3a18444accf080f54c5ebf655fedc781
                 - 2012-12-07 | now | 54f16f045083ae6ebe8b9d9d4a24484e
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/german-par-linux-3.2-utf8.bin.gz"
                    type="tagger" endianness="little-endian" language="de" encoding="UTF-8" tagset="stts"
                    md5="54f16f045083ae6ebe8b9d9d4a24484e"/>

                <!-- FILE: german-chunker-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-04-29 | now | 56ea6ac618bc21d28929a85a6964ff65
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/german-chunker-par-linux-3.2-utf8.bin.gz"
                    type="chunker" endianness="little-endian" language="de" encoding="UTF-8" tagset="tt"
                    md5="56ea6ac618bc21d28929a85a6964ff65"/>
        </target>
        
        <target name="nl">
                <property name="version.nl" value="20130207.0"/>
                
                <!-- FILE: dutch-par-3.1.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2008-06-02 | now | 44bc760c29fb202d2ca5fe5f8acd1dd3
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/dutch-par-3.1.bin.gz"
                    type="tagger" endianness="big-endian" language="nl" encoding="ISO-8859-1" tagset="tt"
                    md5="0fed5cd154759632ff8181ec588a67e3"/>

                <!-- FILE: dutch-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2008-06-02 | ????-??-?? | 22dd271035795747768ead15b2931c75 (dutch-par-linux-3.1)
                 - ????-??-?? | 2013-01-07 | 7d533ea8e8b768f87d9c684e47a59872 (dutch-par-linux-3.1)
                 - 2013-01-07 | now | 40c82daae0c7063eb3eabf1541303fca
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/dutch-par-linux-3.2-utf8.bin.gz"
                    type="tagger" endianness="little-endian" language="nl" encoding="UTF-8" tagset="tt"
                    md5="40c82daae0c7063eb3eabf1541303fca"/>
        </target>
        
        <target name="bg">
                <property name="version.bg" value="20101115.0"/>
                
                <!-- FILE: bulgarian-par-3.1.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2006-02-17 | now | 6a29dc14daf2256eacf036a52add4b9e
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/bulgarian-par-3.1.bin.gz"
                    type="tagger" endianness="big-endian" language="bg" encoding="UTF-8" tagset="btb"
                    md5="6a29dc14daf2256eacf036a52add4b9e"/>
            
                <!-- FILE: bulgarian-par-linux-3.1.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2006-02-17 | now | bd3661679ffe9630f6bd61c59cea391b
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/bulgarian-par-linux-3.1.bin.gz"
                    type="tagger" endianness="little-endian" language="bg" encoding="UTF-8" tagset="btb"
                    md5="bd3661679ffe9630f6bd61c59cea391b"/>
        </target>

        <target name="fr">
                <property name="version.fr" value="20101115.0"/>
                
                <!-- FILE: french-par-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-01-11 | now | e6f2f1ffb6c29e3a08bc11f140c5b9dc
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/french-par-3.2.bin.gz"
                    type="tagger" endianness="big-endian" language="fr" encoding="ISO-8859-1" tagset="stein"
                    md5="e6f2f1ffb6c29e3a08bc11f140c5b9dc"/>
            
                <!-- FILE: french-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-01-11 | now | 41d978f247b23d6fee733da32a55a775
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/french-par-linux-3.2-utf8.bin.gz"
                    type="tagger" endianness="little-endian" language="fr" encoding="UTF-8" tagset="stein"
                    md5="41d978f247b23d6fee733da32a55a775"/>

                <!-- FILE: french-chunker-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2008-06-11 | now | 975e3e306198c9f61f14428621ed87ba
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/french-chunker-par-linux-3.2-utf8.bin.gz"
                    type="chunker" endianness="little-endian" language="fr" encoding="UTF-8" tagset="ftb"
                    md5="975e3e306198c9f61f14428621ed87ba"/>
        </target>
        
        <target name="gr">
                <!--
                 - REC 2012-02-09 - greek model is no longer available
                <property name="version.gr" value="20110429.0"/>
                
        <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/greek-par-linux-3.2-utf8.bin.gz"
                type="tagger" endianness="little-endian" language="gr" encoding="ISO-8859-7"
                md5="a66e844856586fc77893f735c765acba"/>
                -->
        </target>
        
        <target name="it">
                <property name="version.it" value="20101115.0"/>
                
                <!-- FILE: italian-par-3.1.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2008-06-02 | now | e7809f33e72a0e620ec4247ae8ad5a80
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/italian-par-3.1.bin.gz"
                    type="tagger" endianness="big-endian" language="it" encoding="ISO-8859-1" tagset="stein"
                    md5="e7809f33e72a0e620ec4247ae8ad5a80"/>
            
                <!-- FILE: italian-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2009-06-22 | now | 79c03b4cc14c89d58aa1f97a133d01d7
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/italian-par-linux-3.2-utf8.bin.gz"
                    type="tagger" endianness="little-endian" language="it" encoding="UTF-8" tagset="stein"
                    md5="79c03b4cc14c89d58aa1f97a133d01d7"/>
        </target>
        
        <target name="ru">
                <property name="version.ru" value="20101115.0"/>
                
                <!-- FILE: russian-small.par.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-15 | now | 244717e6226f1982a56b6e928cbb3c98
                 -->
            <install-model-file-url url="http://corpus.leeds.ac.uk/mocky/russian-small.par.gz"
                    type="tagger" endianness="little-endian" language="ru" encoding="UTF-8" tagset="mte"
                    md5="244717e6226f1982a56b6e928cbb3c98"/>
        </target>

        <target name="sw">
                <property name="version.sw" value="20101115.0"/>
                
                <!-- FILE: swahili-par-linux-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-03-17 | now | 0df5f70b0cc81a3b437a46a9e0a3d71b
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/swahili-par-linux-3.2.bin.gz"
                    type="tagger" endianness="little-endian" language="sw" encoding="ISO-8859-1" tagset="swatwol"
                    md5="0df5f70b0cc81a3b437a46a9e0a3d71b"/>
        </target>

        <target name="et">
                <property name="version.et" value="20110124.0"/>
                
                <!-- FILE: estonian-par-linux-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-01-24 | now | 4a98b412e36afefbc204fca9e561f5cb
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/estonian-par-linux-3.2.bin.gz"
                    type="tagger" endianness="little-endian" language="et" encoding="UTF-8" tagset="tartu"
                    md5="4a98b412e36afefbc204fca9e561f5cb"/>
        </target>

        <target name="la">
                <property name="version.la" value="20110912.0"/>
                
                <!-- FILE: latin-par-linux-3.2.bin.gz - - - - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-05-07 | 2011-08-19 | f959f8633ef842f069f0331ad19dc8b4
                 - 2011-08-19 | now | bde1f6a63b2c5a658ba25a8eb90832a8
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/latin-par-linux-3.2.bin.gz"
                    type="tagger" endianness="little-endian" language="la" encoding="ISO-8859-1" tagset="brandolini"
                    md5="bde1f6a63b2c5a658ba25a8eb90832a8"/>
        </target>
        
        <target name="es">
                <property name="version.es" value="20130214.0"/>
                
                <!-- FILE: spanish-par-3.1.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2008-06-02 | now | 5ccc79322b7954bfc82923e6123cac04
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/spanish-par-3.1.bin.gz"
                    type="tagger" endianness="big-endian" language="es" encoding="ISO-8859-1" tagset="crater"
                    md5="5ccc79322b7954bfc82923e6123cac04"/>

                <!-- FILE: spanish-par-linux-3.2-utf8.bin.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2011-11-07 | 2013-02-14 | 9770d507bd3cfb30385e1c2d4ce46f89
                 - 2013-02-14 | now | 33359d3deca5f9acab7f3b5b38529e17
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/spanish-par-linux-3.2-utf8.bin.gz"
                    type="tagger" endianness="little-endian" language="es" encoding="UTF-8" tagset="crater"
                    md5="30a9c4deed380e7986a4a76753ecde51"/>
        </target>

        <target name="pt">
                <property name="version.pt" value="20101115.0"/>
                
                <!-- FILE: tree-taggerPT-GZ.tar.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-15 | now | cf9855b4e215fa7a393700aa135830b0
                 -->
            <install-model-file-tar url="http://gramatica.usc.es/~gamallo/tagger/tree-taggerPT-GZ.tar.gz"
                    type="tagger" endianness="little-endian" language="pt" encoding="UTF-8" file="pt.par"
                    md5="cf9855b4e215fa7a393700aa135830b0" tagset="gamallo"/>
        </target>

        <target name="gz">
                <property name="version.gz" value="20101115.0"/>
                
                <!-- FILE: tree-taggerPT-GZ.tar.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-15 | now | cf9855b4e215fa7a393700aa135830b0
                 -->
            <install-model-file-tar url="http://gramatica.usc.es/~gamallo/tagger/tree-taggerPT-GZ.tar.gz"
                    type="tagger" endianness="little-endian" language="gz" encoding="UTF-8" file="gz.par"
                    md5="bd54f16fd3f9147616841d97ba55331d" tagset="gamallo"/>
        </target>
        
        <target name="sl">
                <property name="version.sl" value="20100703.0"/>
                
                <!-- FILE: slovenian.par.gz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-07-03 | now | d6b230483364be5ec0a3054a1b78df2d
                 -->
            <install-model-file-url url="ftp://ftp.ims.uni-stuttgart.de/pub/corpora/slovenian.par.gz"
                    type="tagger" endianness="little-endian" language="sl" encoding="UTF-8"
                    md5="d6b230483364be5ec0a3054a1b78df2d"/>
        </target>

        <target name="zh">
                <property name="version.zh" value="20101115.0"/>
                
                <!-- FILE: tt-lcmc.tgz - - - - - - - - - - - - - - - - - - - - - - - -
                 - 2010-11-15 | now | 7392059e61b5555ab984918e3dea9464
                 -->
            <install-model-file-tar url="http://corpus.leeds.ac.uk/tools/zh/tt-lcmc.tgz"
                    type="tagger" endianness="little-endian" language="zh" encoding="UTF-8" file="zh.par"
                    md5="7392059e61b5555ab984918e3dea9464" tagset="lcmc"/>
        </target>
        
        <macrodef name="model-lang-jar">
                <attribute name="language"/>
                <sequential>
                        <clean-pom/>
                        <generate-pom groupId="de.tudarmstadt.ukp.dkpro.core"
                                artifactId="de.tudarmstadt.ukp.dkpro.core.treetagger-model-@{language}"
                                version="${version.@{language}}"/>
                        <jar destfile="target/treetagger-model-@{language}-${version.@{language}}.jar" compress="true">
                                <fileset dir="target/model-staging">
                                        <include name="META-INF/**/*"/>
                                        <include name="**/lib/*-@{language}-*"/>
                                </fileset>
                        </jar>
                        
                        <install-artifact file="target/treetagger-model-@{language}-${version.@{language}}.jar"
                                groupId="de.tudarmstadt.ukp.dkpro.core" artifactId="de.tudarmstadt.ukp.dkpro.core.treetagger-model-@{language}"
                                version="${version.@{language}}"/>
                        
                        <clean-pom/>
                </sequential>
        </macrodef>
        
        <macrodef name="install-model-file-tar">
                <attribute name="url"/>
                <attribute name="type"/>
                <attribute name="endianness"/>
                <attribute name="language"/>
                <attribute name="tagset" default="default"/>
                <attribute name="encoding"/>
                <attribute name="file"/>
                <attribute name="md5"/>
                <attribute name="prop.verify.md5" default="verify.md5.@{type}.@{language}.@{endianness}"/>
                <attribute name="prop.verify.md5.actual" default="verify.md5.actual.@{type}.@{language}.@{endianness}"/>
                <sequential>
                        <fail unless="outputDir">No output directory set.</fail>
                 <get src="@{url}" dest="${outputDir}/lib/temp-model-archive.tar.gz"/>
                 <gunzip src="${outputDir}/lib/temp-model-archive.tar.gz"/>
                 <delete file="${outputDir}/lib/temp-model-archive.tar.gz"/>
                 <untar src="${outputDir}/lib/temp-model-archive.tar" dest="${outputDir}/lib">
                         <patternset>
                                 <include name="**/@{file}"/>                
                                </patternset>
                         <chainedmapper>
                                 <mapper type="flatten"/>
                                 <firstmatchmapper>
                                         <globmapper from="@{file}" to="@{type}-@{language}-@{endianness}.par"/>
                                 </firstmatchmapper>
                         </chainedmapper>
                 </untar>
                 <delete file="${outputDir}/lib/temp-model-archive.tar"/>
                        
                        <checksum file="${outputDir}/lib/@{type}-@{language}-@{endianness}.par" property="@{md5}" verifyproperty="@{prop.verify.md5}"/>
                        <checksum file="${outputDir}/lib/@{type}-@{language}-@{endianness}.par" property="@{prop.verify.md5.actual}"/>
                        <condition property="checksum.mismatch">
                                <equals arg1="false" arg2="${@{prop.verify.md5}}"/>
                        </condition>
                        <fail if="checksum.mismatch">
MD5 checksum mismatch for [@{type}-@{language}-@{endianness}.par].
Please verify the checksum and if necessary update this script.
Expected: @{md5}
Actual : ${@{prop.verify.md5.actual}}
                        </fail>
                        
                        <generate-model-properties tool="@{type}" language="@{language}" extension="par"
                                variant="@{endianness}">
                         <entry key="url" value="@{url}"/>
                         <entry key="@{type}.tagset" value="@{tagset}"/>
                         <entry key="encoding" value="@{encoding}"/>
                         <entry key="endianness" value="@{endianness}"/>
                        </generate-model-properties>
                </sequential>
        </macrodef>

        <macrodef name="install-model-file-url">
                <attribute name="url"/>
                <attribute name="type"/>
                <attribute name="endianness"/>
                <attribute name="language"/>
                <attribute name="tagset" default="default"/>
                <attribute name="encoding"/>
                <attribute name="md5"/>
                <attribute name="prop.verify.md5" default="verify.md5.@{type}.@{language}.@{endianness}"/>
                <attribute name="prop.verify.md5.actual" default="verify.md5.actual.@{type}.@{language}.@{endianness}"/>
                <sequential>
                        <fail unless="outputDir">No output directory set.</fail>
                 <mkdir dir="${outputDir}/lib"/>
                 <copy todir="${outputDir}/lib">
                         <gzipresource>
                                 <url url="@{url}"/>
                         </gzipresource>
                         <chainedmapper>
                                 <mapper type="flatten"/>
                                 <firstmatchmapper>
                                                <globmapper from="*" to="@{type}-@{language}-@{endianness}.par"/>
                                        </firstmatchmapper>
                         </chainedmapper>
                 </copy>
                        
                        <checksum file="${outputDir}/lib/@{type}-@{language}-@{endianness}.par" property="@{md5}" verifyproperty="@{prop.verify.md5}"/>
                        <checksum file="${outputDir}/lib/@{type}-@{language}-@{endianness}.par" property="@{prop.verify.md5.actual}"/>
                        <condition property="checksum.mismatch">
                                <equals arg1="false" arg2="${@{prop.verify.md5}}"/>
                        </condition>
                        <fail if="checksum.mismatch">
MD5 checksum mismatch for [@{type}-@{language}-@{endianness}.par].
Please verify the checksum and if necessary update this script.
Expected: @{md5}
Actual : ${@{prop.verify.md5.actual}}
                        </fail>
                        
                        <generate-model-properties tool="@{type}" language="@{language}" extension="par"
                                variant="@{endianness}">
                         <entry key="url" value="@{url}"/>
                         <entry key="@{type}.tagset" value="@{tagset}"/>
                         <entry key="encoding" value="@{encoding}"/>
                         <entry key="endianness" value="@{endianness}"/>
                        </generate-model-properties>
                </sequential>
        </macrodef>

        <macrodef name="install-executable-file-tar">
                <attribute name="url"/>
                <attribute name="platform"/>
                <attribute name="file"/>
                <attribute name="md5"/>
                <attribute name="prop.verify.md5" default="verify.md5.@{platform}.@{file}"/>
                <attribute name="prop.verify.md5.actual" default="verify.md5.actual.@{platform}.@{file}"/>
                <sequential>
                        <fail unless="outputDir">No output directory set.</fail>
                 <mkdir dir="${outputDir}/bin/@{platform}"/>
                 <copy todir="${outputDir}/bin/@{platform}">
                         <gzipresource>
                                 <url url="@{url}"/>
                         </gzipresource>
                         <chainedmapper>
                                 <mapper type="flatten"/>
                                 <firstmatchmapper>
                                                <globmapper from="*" to="tree-tagger-@{platform}.tar"/>
                                        </firstmatchmapper>
                         </chainedmapper>
                 </copy>
                 <untar src="${outputDir}/bin/@{platform}/tree-tagger-@{platform}.tar"
                          dest="${outputDir}/bin/@{platform}">
                         <patternset>
                                 <include name="**/@{file}"/>                
                                </patternset>
                         <chainedmapper>
                                 <mapper type="flatten"/>
                         </chainedmapper>
                 </untar>
                        <delete file="${outputDir}/bin/@{platform}/tree-tagger-@{platform}.tar"/>
                        
                        <checksum file="${outputDir}/bin/@{platform}/@{file}" property="@{md5}" verifyproperty="@{prop.verify.md5}"/>
                        <checksum file="${outputDir}/bin/@{platform}/@{file}" property="@{prop.verify.md5.actual}"/>
                        <condition property="checksum.mismatch">
                                <equals arg1="false" arg2="${@{prop.verify.md5}}"/>
                        </condition>
                        <fail if="checksum.mismatch">
MD5 checksum mismatch for [@{platform}/@{file}].
Please verify the checksum and if necessary update this script.
Expected: @{md5}
Actual : ${@{prop.verify.md5.actual}}
                        </fail>
                        
                        <generate-executable-properties url="@{url}" platform="@{platform}" file="@{file}"/>
                        <echo>Installed executable for @{platform} systems</echo>
                </sequential>
        </macrodef>

        <macrodef name="install-executable-file-zip">
                <attribute name="url"/>
                <attribute name="platform"/>
                <attribute name="file"/>
                <attribute name="md5"/>
                <attribute name="prop.verify.md5" default="verify.md5.@{platform}.@{file}"/>
                <attribute name="prop.verify.md5.actual" default="verify.md5.actual.@{platform}.@{file}"/>
                <sequential>
                        <fail unless="outputDir">No output directory set.</fail>
                 <mkdir dir="${outputDir}/bin/@{platform}"/>
                 <copy todir="${outputDir}/bin/@{platform}">
                            <url url="@{url}"/>
                         <chainedmapper>
                                 <mapper type="flatten"/>
                                 <firstmatchmapper>
                                                <globmapper from="*" to="tree-tagger-@{platform}.zip"/>
                                        </firstmatchmapper>
                         </chainedmapper>
                 </copy>
                 <unzip src="${outputDir}/bin/@{platform}/tree-tagger-@{platform}.zip"
                          dest="${outputDir}/bin/@{platform}">
                         <patternset>
                                 <include name="**/@{file}"/>                
                                </patternset>
                         <chainedmapper>
                                 <mapper type="flatten"/>
                         </chainedmapper>
                 </unzip>
                        <delete file="${outputDir}/bin/@{platform}/tree-tagger-@{platform}.zip"/>
                        
                        <checksum file="${outputDir}/bin/@{platform}/@{file}" property="@{md5}" verifyproperty="@{prop.verify.md5}"/>
                        <checksum file="${outputDir}/bin/@{platform}/@{file}" property="@{prop.verify.md5.actual}"/>
                        <condition property="checksum.mismatch">
                                <equals arg1="false" arg2="${@{prop.verify.md5}}"/>
                        </condition>
                        <fail if="checksum.mismatch">
MD5 checksum mismatch for [@{platform}/@{file}].
Please verify the checksum and if necessary update this script.
Expected: @{md5}
Actual : ${@{prop.verify.md5.actual}}
                        </fail>

                        <generate-executable-properties url="@{url}" platform="@{platform}" file="@{file}"/>
                        <echo>Installed executable for @{platform} systems</echo>
                </sequential>
        </macrodef>

        <macrodef name="generate-executable-properties">
                <attribute name="url"/>
                <attribute name="platform"/>
                <attribute name="file"/>
                <attribute name="prop.checksum.md5" default="checksum.md5.@{platform}/@{file}"/>
                <attribute name="prop.checksum.sha1" default="checksum.sha1.@{platform}/@{file}"/>
                <sequential>
                        <checksum file="${outputDir}/bin/@{platform}/@{file}" property="@{prop.checksum.md5}"
                                algorithm="MD5"/>
                        <checksum file="${outputDir}/bin/@{platform}/@{file}" property="@{prop.checksum.sha1}"
                                algorithm="SHA"/>
                        <propertyfile file="${outputDir}/bin/@{platform}/tree-tagger.properties"
                                comment="TreeTagger executable description">
                                <entry key="url" value="@{url}"/>
                                <entry key="platform" value="@{platform}"/>
                                <entry key="downloaded" type="date" value="now"/>
                                <entry key="md5" value="${@{prop.checksum.md5}}"/>
                                <entry key="sha1" value="${@{prop.checksum.sha1}}"/>
                        </propertyfile>
                </sequential>
        </macrodef>
</project>
```





