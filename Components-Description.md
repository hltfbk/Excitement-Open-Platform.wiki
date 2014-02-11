### [reviewed - Alberto]

To understand the components and their interaction in the Excitement Open Platform (<a name="EOP">EOP</a>) 
we just need to start from the EOP architecture in which the most important top-level distinction is between the Linguistic Analysis Pipeline (<a name="LAP">LAP</a>) and the Entailment Core. We separate these two parts in order to (a), on a conceptual level, ensure that the algorithms in the Entailment Core only rely on linguistic analyses in well-defined ways; and (b), on a practical level, make sure that the LAP and the Entailment Core can be run independently of one another (e.g.,to preprocess all data beforehand).

Since it has been shown that deciding entailment on the basis of unprocessed text is a very difficult
endeavor, the Linguistic Analysis Pipeline (LAP) is essentially a series of annotation modules that provide linguistic annotation of the input at various levels. The Entailment Core then performs the actual entailment computation on the basis of the processed text.

The Entailment Core itself can be further decomposed into exactly one Entailment Decision Algorithm
(<a name="EDA">EDA</a>) and zero or more *Components*. An Entailment Decision Algorithm (EDA) is a special Component which computes an entailment decision for a given Text/Hypothesis pair. Trivially, each complete Entailment Core is an EDA. However, the goal of EXCITEMENT is exactly to identify functionalities within Entailment Cores that can be re-used and, for example, combined with other EDAs. Examples of functionalities that are strong candidates for re-usable Components are WordNet (on the knowledge side) and distance computations between text and hypothesis (on the algorithmic side). Both of these can be combined with EDAs of different natures, and should therefore be encapsulated in Components.


### Supported Entailment Decision Algorithms (EDAs):

| EDA                       | Language                | Description                        | 
| --------------------------| :---------------------: | :--------------------------------: |
| BIUTEE                    | English                 | [[link | BIUTEE]]                  |
| DKPro                     |                         | [[link | DKPro EDA]]               |
| Edit Distance             | English,German,Italian  | [[link | Edit Distance EDA]]       |
| TIE(MaxEntClassification) | German,Italian          | [[link | MaxEntClassificationEDA]] |


* 1. [[BIUTEE EDA | BIUTEE]]
* 2. [[DKPro EDA | DKPro EDA]]
* 3. [[Edit Distance EDA | Edit Distance EDA]]
* 4. [[TIE (MaxEntClassification) EDA | MaxEntClassificationEDA]]

### Lexical Resources:
* 1. [[English knowledge resources | BIUTEE#db-based-knowledge-resources]]
* 2. [[Italian knowledge resources | ItalianLexicalResources]]
* 3. [[German knowledge resources | GermanLexicalResources]]
