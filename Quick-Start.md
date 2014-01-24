### [to be reviewed and the procedure tested]

These quick start guides are intended to provide you with some examples (i.e. use cases) that you can follow to install and use EOP in few minutes. No advanced installation options are discussed here - just the basics that will work for most of the users who want to get started.

### Contents:

1. [Downloading and Installing EOP](#Downloading_and_Installing_EOP) [d:2, t:2]
2. [Annotating a single text/hypothesis pair by using a pre-trained model](#Annotating_a_single text/hypothesis_pair_by_using_a_pre-trained_model) [d:1, t:1]
3. [Annotating multiple text/hypothesis pairs by using a pre-trained model] (#Annotating_multiple_text/hypothesis_pairs_by_using_a_pre-trained model) [d:1, t:2]
4. [Creating, testing and evaluating a new model](#Creating_testing_and_evaluating_a_new_model) [d:1, t:3]
5. [Installing and using BIUTEE EDA](#Installing_and_using_BIUTEE_EDA) [d:3, t:5]

For each of the proposed use cases you can see (on their right) the level of difficulty of the task (e.g. d:1) and the lead time (e.g. t:2) needed to complete it. Then for each of these measures a number ranging from 1 to 5 is reported:

* d:1 (easy), d:5 (difficult)
* t:1 (no time consuming), t:5 (time consuming)

These values were assigned by a group of software testing people with medium computer skills who were asked to do the proposed tasks.

***



## 1. <a name="Downloading_and_Installing_EOP"></a>Downloading and Installing EOP

Goal: downloading and installing EOP by using the .tar.gz (gzip) archive file of its distribution.

Prerequisite: [[EOP hardware and software requirements | https://github.com/hltfbk/EOP-1.0.2/wiki/Hardware-Requirements]] have been meet.

Main steps:

1. downloading the .tar.gz (gzip) archive file
3. building the code
2. downloading and installing the file of the resources (i.e. configuration files, models and lexical resources) needed to use the platform.



###  <a name="Downloading_the_EOP_source_code"></a>Downloading the .tar.gz (gzip) archive file

EOP provides different distributions for users. In the running example we will use the source code in the .tar.gz (gzip) archive file that has to be downloaded and unpacked before using it.

* Download the Excitement Open Platform archive file from:  
https:&zwnj;//github.com/hltfbk/Excitement-Open-Platform/archive/v{_version_}.tar.gz

where _version_ refers to the EOP release version you want to install (e.g. 1.1.0).

* Copy the archive file from the directory where it has been saved into the directory where you want to have it, e.g. your home directory:
```
> cp Excitement-Open-Platform-{version}.tar.gz  ~/
```

* Go into your home directory and extract/unpack it, i.e.
```
> cd ~/
> tar -xvzf Excitement-Open-Platform-{version}.tar.gz
```
It will create the directory Excitement-Open-Platform-{_version_} containing the source code.



### Building the EOP code

To compile the source code and "assembly" the produced files, directories and the needed dependencies, the maven tool needs to be used:

From your home directory go into the Excitement-Open-Platform-{_version_} directory, i.e.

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



### Downloading and installing the file of the resources

Resources like WordNet and Wikipedia as well as the configuration files of the platform and the pre-trained models are distributed in a separated archive file that has to be download and unpack before using it:

* Follow this link to download the archive file of the resources:  
http:&zwnj;//hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/{version}.tar/eop-resources-{version}.tar.gz 


* Copy the archive file into the EOP-{_version_} directory created in the previous point, e.g.
```
> cp eop-resources-{version}.tar.gz   ~/Excitement-Open-Platform-{version}/target/EOP-{version}/eop-resources-{version}.tar.gz
```

* From the EOP-{_version_} directory where the archive file has been saved, extract/unpack it, i.e.
```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
> tar -xvzf eop-resources-{version}.tar.gz
```
It will create the directory eop-resources-{_version_} containing all the needed files.

***



## 2. <a name="Annotating_a_single text/hypothesis_pair_by_using_a_pre-trained_model"></a>Annotating a single text/hypothesis pair by using a pre-trained model

Goal: Given two text fragments, one named text and the other named hypothesis, the Entailment task consists in recognizing whether the hypothesis can be inferred from the text. The purpose of this section consists in annotating a single text/hypothesis pair (i.e. predicting if the hypothesis can be inferred from the text) by using one of the pre-trained models of Edit Distance EDA.

Prerequisite: EOP has to be already installed.

Main steps:

* pre-processing the text/hypothesis pair by the needed linguistic pipeline
* annotating the pair with Edit Distance EDA 

The EOPRunner class is an utility class provided with EOP that is able to call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA). It is the simplest way to perform the proposed task.

Go into the EOP-{_version_} directory, i.e.

```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

and call the EOPRunner class with the needed parameters as reported below, i.e.

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner 
       -config ./eop-resources-{version}/configuration-files/EditDistanceEDA_EN.xml
       -test -text "Hubble is a telescope"
       -hypothesis "Hubble is an instrument"
       -output ./eop-resources-{version}/results/
```

where:
- **EditDistanceEDA_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **text** is the text.
- **hypothesis** is the hypothesis.
- **output** is the directory where the result file (results.xml) containing the prediction has to be stored. 

The prediction is saved in the results.xml file in the eop-resources-{_version_}/results/ directory and you can take a look at it by the following command:

```
> cat eop-resources-{version}/results/results.xml
```

Below we reported an example of the results.xml file:

```
<entailment-corpus lang="null">
  <pair id="1" entailment="Entailment" benchmark="N/A" score="0.24084249084248882" confidence="1" task="EOP test">
    <t>Hubble is a telescope</t>
    <h>Hubble is an instrument</h>
  </pair>
</entailment-corpus>
```

The prediction made by the EDA (i.e. **entailment="Entailment"**) means that for Edit Distance EDA there is a relation of Entailment between the text: Hubble is a telescope and the hypothesis: Hubble is an instrument.

***



## 3. <a name="Annotating_multiple_text/hypothesis_pairs_by_using_a_pre-trained model"></a>Annotating multiple text/hypothesis pairs by using a pre-trained model

Goal: Given two text fragments, one named text and the other named hypothesis, the Entailment task consists in recognizing whether the hypothesis can be inferred from the text. The purpose of this section consists in annotating the English RTE-3 data set containing multiple text/hypothesis pairs (i.e. for each of the pairs in the data set we want to know if the hypothesis can be inferred from the text) by using one of the pre-trained models of Edit Distance EDA.

Prerequisite: EOP has to be already installed.

Main steps:

* pre-processing the data set of text/hypothesis pairs by the needed linguistic pipeline
* annotating the data set with Edit Distance EDA 

The EOPRunner class is an utility class provided with EOP that is able to call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA). It is the simplest way to perform the proposed task.

Go into the EOP-{_version_} directory, i.e.
```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

EOPRunner calls the specified LAP for pre-processing the data set and puts the produced files into the directory always specified in the EDA's configuration file by its own parameter (e.g. testDir). Before running EOPRunner you should check that that directory (e.g. /tmp/EN/test/) exists and in case create one (e.g. mkdir -p /tmp/EN/test/). After that you can call the EOPRunner class with the needed parameters as reported below:

```
> java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner
       -config ./eop-resources-{version}/configuration-files/EditDistanceEDA_EN.xml
       -test -testFile ./eop-resources-{version}/data-set/English_test.xml
       -output ./eop-resources-{version}/results/
```

where:
- **EditDistanceEDA_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **textFile** is the data set of the text/hypothesis pairs that has to be annotated.
- **output** is the directory where the result file (EditDistanceEDA_EN.xml_results.xml) containing the predictions has to be stored. 

The annotations are saved in the EditDistanceEDA_EN.xml_results.txt file in the eop-resources-{_version_}/results/ directory and you can take a look at it by the following command:

```
> cat eop-resources-{version}/results/EditDistanceEDA_EN.xml_results.txt
```

Here is an example of such a file:

```
747     NONENTAILMENT   NonEntailment   0.2258241758241779
795     ENTAILMENT      Entailment      0.5741758241758221
60      ENTAILMENT      Entailment      0.24084249084248882
546     NONENTAILMENT   NonEntailment   0.15309690309690516
.....................
.....................
509     ENTAILMENT      Entailment      0.07417582417582214
```

The first and the second column report the T/H pairs ID and the annotation as reported in the gold standard. The third column contains the prediction made by the EDA whereas the last is the confidence level of the prediction. 

***



## 4. <a name="Creating_testing_and_evaluating_a_new_model"></a>Creating, testing and evaluating a new model

Goal: Supervised learning takes a known set of input data and known responses to the data, and seeks to build a predictor model that generates reasonable predictions for the response to new data. The purpose of this section consists in using TIE EDA to create a new model on the English RTE-3 development data set to be tested on the English RTE-3 test data set: we want to use the multiple pairs in the training data set to build a model that can predict, that is for each of the pairs in the test data set, if the hypothesis can be inferred from the text.

Prerequisite: EOP has to be already installed.

Main steps:

* Training TIE on the training data set
 * pre-processing the English RTE-3 data set by the needed linguistic pipeline
 * learning the new model with TIE EDA
* Testing the learned model on the test data set
 * pre-processing the English RTE-3 test set by the needed linguistic pipeline
 * testing the new model on the RTE-3 test data set

The EOPRunner class is an utility class provided with EOP that is able to call both the linguistic analysis pipeline to pre-process the data to be annotated and the selected entailment algorithm (EDA). It is the simplest way to perform the proposed task. We will use the EOPRunner class both for training the EDA and for testing the learned model on the test data set. 



### Training TIE on the training data set

Go into the EOP-{_version_} directory, i.e.

```
> cd  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/
```

Before training the system, TIE asks to check that the model we want to create doesn't already exist and when it exits we would need to remove it. Supposing that we want to create an existing model called: MaxEntClassificationEDAModel_Base+OpenNLP_EN we first need to remove it, i.e.

```
> rm  ~/Excitement-Open-Platform-{version}/target/EOP-{version}/eop-resources-{version}/mode/MaxEntClassificationEDAModel_Base+OpenNLP_EN
```

EOPRunner calls the specified LAP for pre-processing the data set and puts the produced files into the directory always specified in the EDA's configuration file by its own parameter (e.g. trainDir). Before running EOPRunner you should check that that directory (e.g. /tmp/EN/dev/) exists and in case create one (e.g. mkdir -p /tmp/EN/dev/). After that you can call the EOPRunner class with the needed parameters as reported below:

```
java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner
     -config ./eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml
     -train -trainFile ./eop-resources-{version}/data-set/English_dev.xml
```

where:
- **MaxEntClassificationEDA_Base+OpenNLP_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the model that has to be created training the EDA on the training data set.
- **train** means that the selected EDA has to be trained on the specified training data set.
- **trainFile** is the data set of the text/hypothesis pairs that has to be used to train the EDA.

A the end of this phase the new model MaxEntClassificationEDAModel_Base+OpenNLP_EN should be available from the eop-resources-{_version_}/model/ directory.


### Testing the learned model on the test data set

In this phase the model learn in the previous phase is used to annotate the test data set. EOPRunner calls the specified LAP for pre-processing the data set and puts the produced files into the directory always specified in the EDA's configuration file by its own parameter (e.g. testDir). Before running EOPRunner you should check that that directory (e.g. /tmp/EN/test/) exists and in case create one (e.g. mkdir -p /tmp/EN/test/). After that you can call the EOPRunner class with the needed parameters as reported below:

```
java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner
     -config ./eop-resources-{version}/configuration-files/MaxEntClassificationEDA_Base+OpenNLP_EN.xml
     -test -testFile ./eop-resources-{version}/data-set/English_test.xml
     -output ./eop-resources-{version}/results/                        
```

where:
- **MaxEntClassificationEDA_Base+OpenNLP_EN.xml** is the configuration containing the linguistic analysis pipeline, the EDA and the pre-trained model that have to be used to annotate the data to be annotated.
- **test** means that the selected EDA has to make its annotation by using a pre-trained model.
- **textFile** is the data set of the text/hypothesis pairs that has to be annotated.
- **output** is the directory where the result file 
(MaxEntClassificationEDA_Base+OpenNLP_EN.xml_results.txt) containing the predictions has to be stored. 


### Evaluating the created model

The annotation produced above can be evaluated in terms of accuracy, Precision, Recall, and F1 measure by using the scorer available with EOP. The evaluation can be done either during the testing phase (to do that it is sufficient to add the parameter _-score_ to the command line of the previous example) or after the testing phase, e.g.

```
java -Djava.ext.dirs=../EOP-{version}/ eu.excitementproject.eop.util.runner.EOPRunner
     -score -results ./eop-resources-{version}/results/MaxEntClassificationEDA_Base+OpenNLP_EN.xml_results.txt
```

where:
- **results** is the file containing the produced annotations, in this case: ./eop-resources-{version}/results/MaxEntClassificationEDA_Base+OpenNLP_EN.xml_results.txt  

It produces the file ./eop-resources-{version}/results/MaxEntClassificationEDA_Base+OpenNLP_EN.xml_results.xml_results.txt containing the calculated results, e.g.

```
<?xml version="1.0" encoding="UTF-8"?>
<Result EDA_Configuration="MaxEntClassificationEDA_Base+OpenNLP_EN.xml_results.txt">
<Total_Pairs>800</Total_Pairs>
<Accuracy>0.615</Accuracy>
<Positive_Pairs Number="410">
    <Precision>0.60991377</Precision>
    <Recall>0.6902439</Recall>
    <F_Measure>0.6475972</F_Measure>
    <Classified_As_Positive>283</Classified_As_Positive>
    <Classified_As_Negative>127</Classified_As_Negative>
</Positive_Pairs>
<Negative_Pairs Number="390">
    <Precision>0.6220238</Precision>
    <Recall>0.53589743</Recall>
    <F_Measure>0.57575756</F_Measure>
    <Classified_As_Positive>181</Classified_As_Positive>
    <Classified_As_Negative>209</Classified_As_Negative>
</Negative_Pairs>
</Result>
```

***


## 5. <a name="Installing_and_using_BIUTEE_EDA"></a>Installing and using BIUTEE EDA

In the current release installing and using BIUTEE EDA is quite different than using the other EDAs. BIUTEE is by far the most relevant, accurate and complex EDA and that is because we remind to its page for more information:  
https:&zwnj;//github.com/hltfbk/EOP-{_version_}/wiki/BIUTEE


***

