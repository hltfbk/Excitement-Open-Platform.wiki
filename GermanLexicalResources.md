This page keeps information about German Lexical Resource modules (that implements LexicalResource interface) within EXCITEMENT open platform. 

@TODO (update the document, Britta & Gil) 

## List of German Lexical Resources 
For the moment (release 1.0) there are three lexical resources within CORE of EOP. They are:
- DEWakDistributional: A resource based on distributional similarities observed on DEWak corpus. The resource holds 10k most frequent terms and their inter-similarity, and returns lexical rules based on those similarities.  
- DerivBase: The resource holds various forms (inter-POSes) of related derivational words, and returns lexical rules based on this resource.  
- GermaNetWrapper: This is an implementation that interacts with GermaNet to generate lexical rules. Note that GermaNet itself is not provided, and the user has to install it to use. 


## DEWakDistributional (core.component.lexicalknowledge.dewakdistributional.GermanDistSim) 
### Introduction 

This resource implements a German lexical resource based on corpus term distribution. It uses the distance vectors which have been gathered from DeWac, a web corpus for German. The vectors are based on the 10k most frequent words observed in the corpus. Similarity is calculated with five different similarity measures (balAPinc, lin, linOpt, jaccard, dice). Only pairs which achieve a predefined minimum similarity are stored in the resource (for balAPinc: .7, for lin: .6, for linOpt: .6, for jaccard: .8, for dice: .9).
As a confidence score, the resource returns the distributional similarity score which has been calculated for the lemma-POS pairs. Thus, depending on the measure used, it lies between .6 and 1.0.
The DEWakDistributional is a simple LexicalResource and does not support LexicalResourceWithRelation.

### Configurable values 

No values to configure.



## DerivBase (core.component.lexicalknowledge.derivbase.DerivBaseResource) 
### Introduction 
@TODO 
[Some information about this resource. How it is generated, and if it supports relation, list relations. Also, if it supports confidence, describe how it is calculated briefly.] 

### Configurable values 
@TODO 
[ List all configurable values that are exposed in the Constructor, and on the CommonConfig. Show the configuration parameter names and possible values. (match style with Rui's document)  ] 

## GermaNetWrapper (core.component.lexicalknowledge.germanet.GermaNetWrapper) 
### Introduction 
@TODO 
[Some information about this resource. How it is generated, and if it supports relation, list relations. Also, if it supports confidence, describe how it is calculated briefly.] 
[Also, describe that GermaNet itself is not provided] 
[Describe that this resource also supports OwnRelation query]

### Configurable values 
@TODO 
[ List all configurable values that are exposed in the Constructor, and on the CommonConfig. Show the configuration parameter names and possible values. (match style with Rui's document)  ] 
