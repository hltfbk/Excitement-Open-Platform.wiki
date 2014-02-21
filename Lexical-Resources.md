### [under development]

EDAs can use external resources like WordNet, VerbOcean and Wikipedia to make their calculation. Some of these resources are distributed with EOP and ready for use whereas others have to be installed before using them. In the rest of this page we report the available resources and the procedure to create them.


### Content:
1. [Resources Index](#Section_1)
2. [Resources Creation](#Section_2)


## 1. <a name="Section_1"></a>Resources Index

The table below reports the available resources (Resource), which language they can be used with (LG) and if they are ready for use or have to be installed  (INSTL; "YES" if it needs to be installed, "NO" otherwise). When the resources have to be installed, prerequisite (P) refers to the tools you need to have already installed to do that. EDAs that are using those resources are reported too (EDA) whereas the filed description (DESC) contains links to the resource pages. 

| Resource               | LG | INSTL | P     |       EDA      | DESC | 
|----------------------| :------: | :--------: | :--------------: | :---------:    | :---------: |
| Original Lin similarity (proximity, dependency)| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
| Original DIRT| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
| Binary Lin, Dependency Reuters| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
| Binary Lin, Dependency Reuters| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
|BAP| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
|FrameNet| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
|Geo| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
|Reverb| ENG | YES| [MySQL](MySQL)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources)|
| Wikipedia              | ENG <br> ITA | YES <br> YES | [MySQL](MySQL)<br>[MySQL](MySQL)|  BIUTEE,TIE <br> EDITS | [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-sql-based-resources) <br> [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#ItalianWikipedia)|
| Lin similarity (proximity, dependency)| ENG <br> ITA <br> GER| NO <br> NO <br> NO| [Redis](redis)<br>[Redis](redis)<br>[Redis](redis)|  BIUTEE,TIE <br> BIUTEE,TIE<br> BIUTEE,TIE | [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-distributional-similarity) <br> [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#DistributionalResources)<br> [link]()|
| Directional| ENG (Reuters,UKWac) <br> ITA <br> GER | NO <br> NO <br> NO| [Redis](redis)<br>[Redis](redis)<br>[Redis](redis)|  BIUTEE,TIE <br> BIUTEE,TIE <br> BIUTEE,TIE | [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-distributional-similarity) <br> [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#DistributionalResources)<br> [link]()|
| DIRT| ENG| NO | [Redis](redis)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-distributional-similarity)|
| Reverb| ENG| NO | [Redis](redis)|  BIUTEE| [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/English-Knowledge-Resources#wiki-distributional-similarity)|
| DErivBase | GER | NO | -  | TIE  | [link](GermanLexicalResources) |
| DewakDistributional | GER | NO | - | TIE | [link](GermanLexicalResources) |
| GermaNet | GER |  YES | GermaNet XML files installed | TIE  | [link](GermanLexicalResources) |
| TransDM | GER | NO |- | TIE | [link](GermanLexicalResources) |
| Italian WordNet  | ITA  |  NO  | - | EDITS |  [link](https://github.com/hltfbk/Excitement-Open-Platform/wiki/ItalianLexicalResources#ItalianWordNet)                       |
| resource N             | ITA  |     NO     |                 |  EDITS* |     link                       |

\* The resource is available for this EDA only. Other EDAs cannot use it. It could be due to the fact that the resource does not implement the expected interface yet and so the other EDAs cannot deal with it.

#### Resources available by language:

* [[English resources |English-Knowledge-Resources]]
* [[German resources | GermanLexicalResources]]
* [[Italian resources | ItalianLexicalResources]]



## 2. <a name="Section_2"></a>Resources Creation

* [Distributional similarity](Distributional-similarity)
* [Wikipedia lexical miner](Wikipedia-lexical-miner)