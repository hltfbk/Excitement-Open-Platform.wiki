EDAs can use external resources like WordNet, VerbOcean and Wikipedia to make their calculation. Some of these resources are distributed with EOP and ready for use whereas others have to be installed before using them. In the rest of this page we report the available resources and for some of them the procedure that has been used to create them.


### Content:
1. [Resources Index](#Section_1)
2. [Resources Creation](#Section_2)


## 1. <a name="Section_1"></a>Resources Index

The table below reports the available resources (Resource), which language they can be used with (LG) and if they are ready for use or have to be installed  (INSTL; "YES" if it needs to be installed, "NO" otherwise). When the resources have to be installed, prerequisite (P) refers to the tools you need to have already installed to do that. EDAs that are using those resources are reported too (EDA) whereas the filed description (DES) contains links to the resource pages. 

| Resource               | LG | INSTL | P     |       EDA      | DES | 
|----------------------| :------: | :--------: | :--------------: | :---------:    | :---------: |
| Lin similarity (proximity, dependency)| 
[ENG](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#lin-proximity-based)
<br> 
[ITA](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#DistributionalResources)
<br> 
[GER]()
| NO <br> NO <br> NO| [Redis](redis)<br>[Redis](redis)<br>[Redis](redis)|  BIUTEE,TIE <br> BIUTEE,TIE<br> BIUTEE,TIE |

| Directional| 
[ENG (Reuters,UKWac)](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#directional-similarities-reuters)  
<br> 
[ITA](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#DistributionalResources)
<br> 
[GER]()
| NO <br> NO <br> NO| [Redis](redis)<br>[Redis](redis)<br>[Redis](redis)|  BIUTEE,TIE <br> BIUTEE,TIE <br> BIUTEE,TIE |

| DIRT | [ENG](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#dirt-reuters-redis-based) | NO | [Redis](redis)|  BIUTEE| 

| Reverb | [ENG](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#distributional-similarity-with-global-constraints-reverb-redis-based) | NO | [Redis](redis)|  BIUTEE| 

| Wikipedia | [ENG](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wikipedia)
<br> 
[ITA](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#ItalianWikipedia) | YES <br> YES | [Redis](Redis)<br>[MySQL](MySQL)|  BIUTEE,TIE <br> EDITS | 
 
|Geo| [ENG](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#geo-geographical-knowledge-resource) | YES| [Redis](Redis)|  BIUTEE| 

| GermaNet | [GER](GermanLexicalResources) | YES | GermaNet XML files installed | TIE  | 

| DErivBase | [GER](GermanLexicalResources) | NO | -  | TIE  | 

| DewakDistributional | [GER](GermanLexicalResources) | NO | - | TIE | 

| Italian WordNet  | [ITA](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#ItalianWordNet) |  NO  | - | EDITS |
                    |

\* We use an asterisk (i.e. \*) to mark resources that are available for a specific EDA only. Other EDAs cannot use it. It could be due to the fact that the resource does not implement the expected interface yet and so the other EDAs cannot deal with it.

#### Resources available by language:

* [[English resources |English-Knowledge-Resources]]
* [[German resources | GermanLexicalResources]]
* [[Italian resources | ItalianLexicalResources]]



## 2. <a name="Section_2"></a>Resources Creation

* [Distributional similarity](Distributional-similarity)
* [Wikipedia lexical miner](Wikipedia-lexical-miner)
