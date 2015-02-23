The [EXCITEMENT Open Platform](http://hltfbk.github.io/Excitement-Open-Platform/) (EOP) is a generic architecture and a comprehensive implementation for textual inference in multiple languages. The platform includes state-of-art algorithms, a large number of knowledge resources, and facilities for experimenting and testing innovative approaches. 

**This documentation is for the EOP developers only**. In contrast users who want to use EOP as it is should use the documentation of the released EOP distributions that are available from: http://hltfbk.github.io/Excitement-Open-Platform/

#### Release Schedule 
EOP 1.2.2  

date: March 2015  

new features: 

* Scorer for evaluating multi-class classification problems (e.g. Entailment, Contradiction, Unknown).


TO DO:

* LAP based on DKPro 1.7 (developers who are interested in)

* Scorer for evaluating multi-class classification problems (e.g. Entailment, Contradiction, Unknown). (Roberto) [done]

* reorganizing the Artifactory's repositories; some artifacts are in a wrong place and have to be moved  (Roberto)

* Bulgarian pipeline (Iliana):
  * moving CLARK (Bulgarian pipeline) data from lap/resources to a jar file and use it as a dependency
  * allowing CLARK to be use with EOPRunner from the command line

* removing src/site from the EOP project (Roberto)

* the issues tracker in GitHub seems to report a number of issues, some of which may be already been resolved. May we check? (Meni and Roberto)

* check if we can remove the directories derivbase, dewakdistributional-data-10k and dewakdistributional-data from the eop-resources file (they are already in GitHub). Other files to be removed? (Meni)

* AdArte EDA uses an aligner component that has been deprecated; moved to the new on. (Roberto) 





