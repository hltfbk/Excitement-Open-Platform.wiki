The Excitement Open Platform (EOP) is an open source software platform containing state-of-the-art algorithms for recognizing entailment relations between two portions of text: given two text fragments, one named "text" and the other named "hypothesis", the task consists in recognizing whether the hypothesis can be inferred from the text. EOP is a main product of the EXCITEMENT project (http://www.excitement-project.eu/).

## Introduction
As regards the EOP system architecture the most important top-level distinction is between the Linguistic Analysis Pipeline ([[LAP]]) and the [[Entailment Core]]. We separate these two parts in order to (a), on a conceptual level, ensure that the algorithms in the [[Entailment Core]] only rely on linguistic analyses in well-defined ways; and (b), on a practical level, make sure that the [[LAP]] and the [[Entailment Core]] can be run independently of one another (e.g.,to preprocess all data beforehand).

Since it has been shown that deciding [[entailment]] on the basis of unprocessed text is a very difficult
endeavor, the Linguistic Analysis Pipeline ([[LAP]]) is essentially a series of annotation modules that provide linguistic annotation on various layers for the input. The [[Entailment Core]] then performs the actual [[entailment]] computation on the basis of the processed text.

The [[Entailment Core]] itself can be further decomposed into exactly one Entailment Decision Algorithm
([[EDA]]) and zero or more [[Components]]. An Entailment Decision Algorithm ([[EDA]]) is a special Component which computes an [[entailment]] decision for a given [[Text/Hypothesis pair]]. Trivially, each complete Entailment Core is an [[EDA]]. However, the goal of EXCITEMENT is exactly to identify functionality within [[Entailment Cores]] that can be re-used and, for example, combined with other [[EDA]]s. Examples of functionality that are strong candidates for [[Components]] are [[WordNet]] (on the [[knowledge]] side) and [[distance]] computations between text and hypothesis (on the [[algorithmic]] side). Both of these can be combined with [[EDA]]s of different natures, and should therefore be encapsulated in [[Components]].

