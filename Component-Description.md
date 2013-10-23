The EOP entailment core can be decomposed into exactly one Entailment Decision Algorithm
(EDA) and zero or more Components. An Entailment Decision Algorithm is a Component which takes a Text-Hypothesis pair and returns one of a small set of answers. A complete entailment recognition system is trivially an EDA. However, in the interest of re-usability, generic parts of the system should be made into individual Components. Entailment Decision Algorithms communicate with Components through generic specified interfaces. Component cover both "static" functionality (that is, knowledge) and "dynamic" functionality (that is, algorithms).

### Supported Entailment Decision Algorithms (EDAs):
* 1. [[The BIUTEE EDA | BIUTEE]]
* 2. [[Edit Distance EDA | Edit Distance EDA]]
* 3. [[The TIE (MaxEntClassification) EDA | MaxEntClassificationEDA]]

### Lexical Resources:
* 1. [[Doc for the English knowledge resources | BIUTEE#db-based-knowledge-resources]]
* 2. [[Doc for the Italian knowledge resources | Italian Lexical Resources]]
* 3. [[Doc for the German knowledge resources | GermanLexicalResources]]
