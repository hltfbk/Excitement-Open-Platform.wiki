The Linguistic Analysis Pipeline (LAP) is a collection of annotation components for Natural Language Processing (NLP) where component integration is based on the Apache UIMA framework, and this is achieved by using the <a href="https://code.google.com/p/dkpro-core-asl/" target="_blank">DKPro tool</a>.  
The table below reports the available pipelines (Pipeline), which language they can be used with (LG) and if they are ready for use or have to be installed  (INSTL; "YES" if it needs to be installed, "NO" otherwise). EDAs that are currently using those pipelines are reported too (EDA) whereas the field description (DESC) contains links to the pipeline pages. 

| Pipeline               | LG | INSTL |       EDA      | DESC | 
|----------------------| :------: | :--------: | :---------: | :---------: |
| OpenNLP | ENG,ITA,GER | NO | BIUTEE,EditDistance,TIE | <a href="https://opennlp.apache.org/" target="_blank">link</a> |
| TextPro | ITA | YES | EditDistance | <a href="http://textpro.fbk.eu/" target="_blank">link</a> |
| TreeTagger | ENG,ITA,GER | YES | EditDistance,TIE,P1EDA,AdArte |  <a href="http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/" target="_blank">link</a> |
| CLaRK | BUL | NO | EditDistance |  <a href="https://annomarket.com/shopfront/displayItem/54" target="_blank">link</a> |

\* We use an asterisk to highlight those pipelines that are available for a specific EDA only. Other EDAs cannot use it. It could be due to the fact that the pipeline does not implement the expected interface yet.
