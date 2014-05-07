This page reports the experiments did by users and the results they obtained. This allows other users to replicate experiments under the same condition and to avoid doing experiments that have already been done. 

Users that would like to share their results with the other EOP members can either upload their results into this page directly (a GitHub account is needed) or they can contact the EOP members by the provided mailing lists. 

#### Experiments:

| EDA | Data | Language | Lexical<br>Resources| Results <br> (F1) | Exp |
| --- | :--: | :-------: | :------------------: | :---------: | ----------- |
| | | | | | |
| [BIUTEE](#BIUTEE) | | | | | |
| | RTE-3 | EN | WordNet, CatVar |       | [link](#B_1) |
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

Configuration ID: biutee_wordnet_catvar

Data Set: RTE-3  
Language: EN  
Lexical Resources: WordNet, CatVar  
Results(Accuracy): ----

Author name: Omer Levy
Affiliation: Bar-Ilan University 
Contact:  

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/BIUTEE/DE/RTE-3/biutee_wordnet_catvar.tgz)


***


### <a name="EDITS"></a>EditDistance EDA
 
<p></p>
**EXPERIMENT:** <a name="E1"></a>E1

Configuration ID: EditDistanceEDA_DE

Data Set: RTE-3  
Language: DE  
Lexical Resources: none  
Results(Accuracy): 0.61250  

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/DE/RTE-3/EditDistanceEDA_DE.tgz)


<p></p>
**EXPERIMENT:** <a name="E2"></a>E2

Configuration ID: EditDistanceEDA_DE_WordNet

Data Set: RTE-3  
Language: DE  
Lexical Resources: WordNet   
Results(Accuracy): 0.61375  

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/DE/RTE-3/EditDistanceEDA_DE_WordNet.tgz)


<p></p>
**EXPERIMENT:** <a name="E3"></a>E3

Configuration ID: EditDistanceEDA_EN

Data Set: RTE-3  
Language: EN  
Lexical Resources: none  
Results(Accuracy): 0.62375  

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/EN/RTE-3/EditDistanceEDA_EN.tgz)


<p></p>
**EXPERIMENT:** <a name="E4"></a>E4

Configuration ID: EditDistanceEDA_EN_WordNet

Data Set: RTE-3  
Language: EN  
Lexical Resources: WordNet   
Results(Accuracy): 0.64375  

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/EN/RTE-3/EditDistanceEDA_EN_WordNet.tgz)


<p></p>
**EXPERIMENT:** <a name="E5"></a>E5

Configuration ID: EditDistanceEDA_IT

Data Set: RTE-3  
Language: IT   
Lexical Resources: none  
Results(Accuracy): 0.60625  

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu  

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/IT/RTE-3/EditDistanceEDA_IT.tgz)


<p></p>
**EXPERIMENT:** <a name="E6"></a>E6

Configuration ID: EditDistanceEDA_IT_WordNet

Data Set: RTE-3  
Language: IT    
Lexical Resources: WordNet   
Results(Accuracy): 0.61625  

Author name: Roberto Zanoli  
Affiliation: Fondazione Bruno Kessler (FBK)  
Contact Information: zanoli [at] fbk.eu 

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/IT/RTE-3/EditDistanceEDA_IT_WordNet.tgz)


***


### <a name="TIE"></a>TIE EDA
 
<p></p>
**EXPERIMENT:** <a name="T1"></a>T1

Configuration ID: MaxEntClassificationEDA_Base+DS+DBPos+TP+TPPos+TS_DE

Data Set: RTE-3  
Language: DE  
Lexical Resources: --------------  
Results(Accuracy): 0.62875   

Author name: Günter Neumann  
Affiliation: Deutsche Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)  
Contact Information: neumann [@] dfki.de

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/TIE/DE/RTE-3/MaxEntClassificationEDA_Base+DS+DBPos+TP+TPPos+TS_DE.tgz)


<p></p>
**EXPERIMENT:** <a name="T2"></a>T2

Configuration ID: MaxEntClassificationEDA_Base+GNPos+DBPos+TP+TPPos+TS_DE

Data Set: RTE-3  
Language: DE  
Lexical Resources: -----------   
Results(Accuracy): 0.63125  

Author name: Günter Neumann  
Affiliation: Deutsche Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)  
Contact Information: neumann [@] dfki.de

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/TIE/DE/RTE-3/MaxEntClassificationEDA_Base+GNPos+DBPos+TP+TPPos+TS_DE.tgz)


<p></p>
**EXPERIMENT:** <a name="T3"></a>T3

Configuration ID: MaxEntClassificationEDA_Base+GNPos+DS+DBPos+TP+TPPos+TS_DE

Data Set: RTE-3  
Language: DE   
Lexical Resources: none  
Results(Accuracy): 0.63125  

Author name: Günter Neumann  
Affiliation: Deutsche Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)  
Contact Information: neumann [@] dfki.de

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/TIE/EN/RTE-3/MaxEntClassificationEDA_Base+GNPos+DS+DBPos+TP+TPPos+TS_DE.tgz)


<p></p>
**EXPERIMENT:** <a name="T4"></a>T4

Configuration ID: MaxEntClassificationEDA_Base+VO+TP+TPPos+TS_EN

Data Set: RTE-3  
Language: EN  
Lexical Resources: -------------   
Results(Accuracy): 0.64000   

Author name: Günter Neumann  
Affiliation: Deutsche Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)  
Contact Information: neumann [@] dfki.de

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/TIE/EN/RTE-3/MaxEntClassificationEDA_Base+VO+TP+TPPos+TS_EN.tgz)


<p></p>
**EXPERIMENT:** <a name="T5"></a>T5

Configuration ID: MaxEntClassificationEDA_Base+WN+TP+TPPos+TS_EN

Data Set: RTE-3  
Language: EN    
Lexical Resources: ------------
Results(Accuracy): 0.6525  

Author name: Günter Neumann  
Affiliation: Deutsche Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)  
Contact Information: neumann [@] dfki.de

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/TIE/IT/RTE-3/MaxEntClassificationEDA_Base+WN+TP+TPPos+TS_EN.tgz)


<p></p>
**EXPERIMENT:** <a name="T6"></a>T6

Configuration ID: MaxEntClassificationEDA_Base+WN+VO+TP+TPPos+TS_EN

Data Set: RTE-3  
Language: EN     
Lexical Resources: ---------------  
Results(Accuracy): 0.64625   

Author name: Günter Neumann  
Affiliation: Deutsche Forschungszentrum für Künstliche Intelligenz GmbH (DFKI)  
Contact Information: neumann [@] dfki.de

[Download the configuration file, model and results](http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/EOP1.1.2/configurations/EDITS/TIE/RTE-3/MaxEntClassificationEDA_Base+WN+VO+TP+TPPos+TS_EN.tgz)


***
