This page reports the experiments did by users and the results they obtained. This allows other users to replicate experiments under the same condition and to avoid doing experiments that have already been done. 

Users that would like to share their results with the other EOP members can either upload their results into this page directly (a GitHub account is needed) or they can contact the EOP members by the provided mailing lists. 

#### Experiments:

| EDA | Data | Language | Lexical<br>Resources| Results <br> (F1) | Exp |
| --- | :--: | :-------: | :------------------: | :---------: | ----------- |
| | | | | | |
| [BIUTEE](#BIUTEE) | | | | | |
| | RTE-3 | EN | none |       | [link](#B_1) |
| | | | | | |
| [EDITS](#EDITS) | | | | | |
| | RTE-3 | DE | none |       | [link](#E_1)  |
| | RTE-3 | DE | none |       | [link](#E_2)  |
| | RTE-3 | EN | none |       | [link](#E_3)  |
| | RTE-3 | EN | none |       | [link](#E_4)  |
| | RTE-3 | IT | none |       | [link](#E_5)  |
| | RTE-3 | IT | none |       | [link](#E_6)  |
| | | | | | |
| [TIE](#TIE) | | | | | |
| | RTE-3 | EN | none |       | [link](#T_1)  |
| | RTE-3 | EN | none |       | [link](#T_2)  |
| | RTE-3 | EN | none |       | [link](#T_3)  |
| | RTE-3 | EN | none |       | [link](#T_4)  |
| | RTE-3 | EN | none |       | [link](#T_5)  |
| | RTE-3 | EN | none |       | [link](#T_6)  |

***

### <a name="BIUTEE"></a>BIUTEE EDA

<p></p>
**EXPERIMENT:** <a name="B1"></a>B1

Author name: Omer Levy	```
Affiliation: Bar-Ilan University 
Contact:   

Data set: English RTE-3  
Lexical Resources: none 

***

### <a name="EDITS"></a>EditDistance EDA
 
<p></p>
**EXPERIMENT:** <a name="E1"></a>E1

Data Set: RTE-3  
Language: DE  
Lexical Resources: none  
Results(Accuracy): 0.61250  
[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/DE/RTE-3/EditDistanceEDA_DE.tgz)

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  


<p></p>
**EXPERIMENT:** <a name="E2"></a>E2

Data Set: RTE-3  
Language: DE  
Lexical Resources: WordNet   
Results(Accuracy): 0.61375  
[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/DE/RTE-3/EditDistanceEDA_DE_WordNet.tgz)

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  


<p></p>
**EXPERIMENT:** <a name="E3"></a>E3

Data Set: RTE-3  
Language: EN  
Lexical Resources: none  
Results(Accuracy): 0.62375  
[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/EN/RTE-3/EditDistanceEDA_EN.tgz)

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  


<p></p>
**EXPERIMENT:** <a name="E4"></a>E4

Data Set: RTE-3  
Language: EN  
Lexical Resources: WordNet   
Results(Accuracy): 0.64375  
[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/EN/RTE-3/EditDistanceEDA_EN_WordNet.tgz)

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  


<p></p>
**EXPERIMENT:** <a name="E5"></a>E5

Data Set: RTE-3  
Language: IT   
Lexical Resources: none  
Results(Accuracy): 0.60625  
[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/IT/RTE-3/EditDistanceEDA_IT.tgz)

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  


<p></p>
**EXPERIMENT:** <a name="E6"></a>E6

Data Set: RTE-3  
Language: IT    
Lexical Resources: WordNet   
Results(Accuracy): 0.61625  
[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/IT/RTE-3/EditDistanceEDA_IT_WordNet.tgz)

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu 

***


### <a name="TIE"></a>TIE

<p></p>
**EXPERIMENT:** <a name="2"></a>EXP_2

Author name: Madhumita 
<br/>Affiliation: Deutsches Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)
<br/>Contact: madhumita.madhumita@dfki.de
<br/>
<br/>Data set: English RTE-3
<br/>Lexical Resources: none

Results:
```
<?xml version="1.0" encoding="UTF-8"?>
<Result EDA_Configuration="MaxEntClassificationEDA_Base+OpenNLP_EN.xml_results.txt">
	<Total_Pairs>800</Total_Pairs>
	<Accuracy>0.615</Accuracy>
	<Positive_Pairs Number="410">
		<Precision>0.60944206</Precision>
		<Recall>0.6926829</Recall>
		<F_Measure>0.6484018</F_Measure>
		<Classified_As_Positive>284</Classified_As_Positive>
		<Classified_As_Negative>126</Classified_As_Negative>
	</Positive_Pairs>
	<Negative_Pairs Number="390">
		<Precision>0.6227545</Precision>
		<Recall>0.53333336</Recall>
		<F_Measure>0.5745857</F_Measure>
		<Classified_As_Positive>182</Classified_As_Positive>
		<Classified_As_Negative>208</Classified_As_Negative>
	</Negative_Pairs>
</Result>
```
Configuration file content:
```
<?xml version="1.0" encoding="utf-8"?>

<!DOCTYPE configuration [
<!ENTITY myVar "Some common #PCDATA that can be reused... ">
]>
<!--
 Description: Given a certain configuration, the EDA - named MaxEntClassificationEDA -
 can be trained over a specific data set in order to optimize its performance based on Maximum Entropy Modeling.
 MaxEntClassificationEDA learns a binary classifier for deciding the entailment problem. The supervised learner
 receives a number of features which are provided through the interplay of different processing components and
 knowledge sources. A configuration file, like this, specifies these components and knowledge sources together
 with settings of the learner.
 
 The common structure of a configuration file for MaxEntClassificationEDA is as follows (for further detail
 also visit https://github.com/hltfbk/Excitement-Open-Platform/wiki/MaxEntClassificationEDA):
 
 - It begins with a specification of platform specific settings in the section "PlatformConfiguration" for
 selecting the EDA, the language and eventually the LPA (Linguistic Pipeline Analysis).
 - It follows the names of the processing components to use, where for each component a separate section is
 defined.
 - As minimal configuration the base processing components named "BagOfWordsScoring" and "BagOfLemmasScoring"
 have to be specified, which provide bag of words and bag of lemmas features.
 - If a processing component also makes use of a knowledge base, then this knowledge base has to be introduced
 via its own section and referenced via the "name" parameter in the corresponding processing component
 that uses this knowledge base.
 - Finally, the parameters for the learning and application phases of the activated EDA have to be specified viz.
 the model file, locations of training and test data, control parameters for the classifier,
 and the list of components to run.
 Note, that the name of the EDA in the "activatedEDA" property of the "PlatformConfiguration" and the name
 of this last section must be equal.
 -->

<configuration>

	<section name="PlatformConfiguration">
		<property name="activatedEDA">eu.excitementproject.eop.core.MaxEntClassificationEDA</property>
		<property name="language">EN</property>
		<property name="activatedLAP">eu.excitementproject.eop.lap.dkpro.OpenNLPTaggerEN</property>
	</section>
	
	<section name="BagOfWordsScoring">
	</section>
	
	<section name="eu.excitementproject.eop.core.MaxEntClassificationEDA">
		<property name="modelFile">eop-resources-1.1.1/model/MaxEntClassificationEDAModel_Base+OpenNLP_EN</property>
		<property name="trainDir">/tmp/EN/dev/</property>
		<property name="testDir">/tmp/EN/test/</property>
		<property name="classifier">10000,1</property>
		<property name="Components">BagOfWordsScoring</property>
	</section>

</configuration>

```


***
