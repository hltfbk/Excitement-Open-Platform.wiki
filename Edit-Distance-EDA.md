# Web Page under construction

<script type="text/javascript">

  document.write('Hello World!');
  document.write(productId);

</script>

Edit distance EDA casts textual entailment as the problem of mapping the whole
content of H into the content of T. Mappings are performed as sequences of editing
operations (i.e. insertion, deletion, substitution of text portions) needed to transform T
into H, where each edit operation has a cost associated with it. Different costs mean different distance functions. These are the most commonly used:

• Levenshtein or edit distance (Levenshtein 1965): allows insertions, deletions and substitutions. In the simplified definition, all the operations cost 1. This can be rephrased as the minimal number of insertions, deletions and substitutions to make two strings equal. The distance is symmetric.

• Hamming distance (Sankoff and Kruskal 1983): allows only substitutions, which cost 1. The distance is symmetric.

• Episode distance (Das et al. 1997): allows only insertions which cost 1. This distance is not symmetric.

Given a certain configuration, the Edit Distance EDA can be trained over a specific data set in order to optimize its
* performance. In the training phase this class produces a distance model for the data set, which
* includes a distance threshold that best separates the positive and negative examples in the training data.
* During the test phase it applies the calculated threshold, so that pairs resulting in a distance below the
* threshold are classified as ENTAILMENT, while pairs above the threshold are classified as NONENTAILMENT.
* <code>EditDistanceEDA</code> uses <code>FixedWeightEditDistance</code> for calculating edit distance
* between each pair of T and H. 

As it has also been described in other sections of the present documentation EDAs are algorithms designed to take a decision (i.e. entailment/non-entailment) whereas components are instead algorithms calculating measures that are used by EDAs to predict entailment/non-entailment relations among T-H pairs. In the rest of the section we will see what the available EDAs are, the distance components that can be used with and the configuration files needed to run those EDAs. 

### Available EDAs

Two different types of Edit Distance EDA are available with the current release of the software: 

**EditDistanceEDA** uses the weights of the edit distance operations as specified in its configuration file. 

**EditDistancePSOEDA** calculates the weights automatically on a specified data set by using Particle Swarm Optimization (PSO): Kennedy, J.; Eberhart, R. (1995). Particle Swarm Optimization. Proceedings of IEEE International Conference on Neural Networks IV. pp. 1942–1948. Basically PSO works by having a population (swarm) of candidate solutions (particles). These particles are moved around in the search-space according to a few formulae. The movements of the particles are guided by their own best known position in the search-space as well as the entire swarm's best known position. When improved positions are being discovered these will then come to guide the movements of the swarm. The process is repeated until stopping criteria is meet. It is hoped, but not guaranteed, that a satisfactory solution will eventually be discovered.


### Distance Components

In the previous sections we have seen that EDAs are algorithms designed to take a decision (i.e. entailment/non-entailment). Distance components are instead algorithms calculating a distance measure between T-H pairs that are used by EditDistanceEDA and EditDistancePSOEDA to predict entailment/non-entailment relations among T-H pairs. The available distance components are:

**FixedWeightTokenEditDistance** is a token-based distance algorithm, with edit operations defined over sequences of tokens of T and H.

**FixedWeightLemmaEditDistance** is a token-based distance algorithm, with edit operations defined over sequences of lemmas of tokens of T and H.

Both the components can be set to work with different weight of the distance edit operations so that basically they can produce a number of distance functions like those reported above (i.e. Levenshtein, Hamming, Episode). 


### Configuration File

Configuration files are used to create and use a particular instance of an EDA. With them is for example possible to specify which resources the EDA has to use (e.g. WordNet), the data set to be annotated and so on. With the platform we provide 3 configuration files for EditDistanceEDA and other 3 for EditDistancePSOEDA.

**EditDistanceEDA files**:

• EditDistanceEDA_DE.xml (model for German language)  
• EditDistanceEDA_EN.xml (model for English language)  
• EditDistanceEDA_IT.xml (model for Italian language)  

**EditDistancePSOEDA files**:

• EditDistancePSOEDA_DE.xml (model for German language)  
• EditDistancePSOEDA_EN.xml (model for English language)  
• EditDistancePSOEDA_IT.xml (model for Italian language)  

All these file are distributed as part of the eop-resources package and they can be seen as the starting point to work with Edit Distance EDA. The structure and values in these configuration files are explained in the table below. 

===Common settings===

{|

|-
! Section
! Property
! Value
! Requirement

|-
| <tt>PlatformConfiguration</tt>
| <tt>activatedEDA</tt>
| The common setting for selecting the EDA. The default value here is <tt>eu.excitementproject.eop.core.EditDistanceEDA</tt>.
| N/A

|-
| <tt>PlatformConfiguration</tt>
| <tt>language</tt>
| For the moment, <tt>EditDistanceEDA</tt> as well as <tt>EditDistancePSOEDA</tt> support English (<tt>EN</tt>), German (<tt>DE</tt>), and Italian (<tt>IT</tt>). 
In principle, the EDA is language-independent.
| N/A

|-
| <tt>PlatformConfiguration</tt>
| <tt>activatedLAP</tt>
| The linguistic analysis pipeline needed to produce input for the EDA. 
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br /> 
[EditDistanceEDA|EditDistancePSOEDA]</tt>
| <tt>modelFile</tt>
| The name of the model learnt by the EDA during the training phase. The model will be used by the EDA to annotate the data of the test data.
We use a convention that gives informative names to the models -- they include the specified model file name (e.g. EditDistanceEDA_IT_Model) as well as the name of the component used by the EDA and the selected instances (e.g. if EditDistanceEDA_IT_Model is the name of the model as specified in the configuration file and FixedWeightTokenEditDistance is the component to be used with its basic instance then the saved model will be called: EditDistanceEDA_IT_Model_FixedWeightTokenEditDistance_basic).

| For training, the model file should <b>NOT</b> exist.

|-
| <tt>eu.excitementproject.eop.core.<br />
[EditDistanceEDA|EditDistancePSOEDA]</tt>
| <tt>trainDir</tt>
| The directory containing the training data, as produced by the LAP 
(in <tt>xmi</tt> format).
| The directory should exist.

|-
| <tt>eu.excitementproject.eop.core.<br />
[EditDistanceEDA|EditDistancePSOEDA]</tt>
| <tt>testDir</tt>
| The directory containing the test data, as produced by the LAP 
(in <tt>xmi</tt> format).
| The directory should exist.

|-
| <tt>eu.excitementproject.eop.core.<br />
[EditDistanceEDA|EditDistancePSOEDA]</tt>
| <tt>measure</tt>
| The measure to be optimized: accuracy vs f1
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
[EditDistanceEDA|EditDistancePSOEDA]</tt>
| <tt>components</tt>
| The component used by the EditDistanceEDA for distance computations. The components may require themselves additional parameters, which are specified in sections specific to each of them. 
These sections are identified through the name of the component provided as value through this XML tag. 
These components are available:

<ol>
    <li>FixedWeightTokenEditDistance</li>
    <li>FixedWeightLemmaEditDistance</li>
</ol>

| N/A


|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistanceEDA</tt>
| <tt>weights</tt>
| These are real valued weights for each string edit operation, used by the distance computation component.
Levenshtein distance can be obtained setting the weights of deletion, insertion and substitution operations to 1. Hamming distance, setting to 1 substitution and to a much more higher value deletion and insertion (e.g. 1000). Episode distance, setting to 1 insertion and to a much more higher value deletion and substitution (e.g. 1000).
| N/A


|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>maxIteration</tt>
| The max number of iteration of PSO. 
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>errorTolerance</tt>
| When the error tollerance is satisfied, PSO stops.
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>maxIterationWithoutChanges</tt>
| PSO stops when the max number of iteration is reached that is without any changes in the results.
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>swarmSize</tt>
| The swarm size (i.e. the number of particles).
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>processors</tt>
| The number of processors to be used to run PSO.
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>deleteValuesRange</tt>
| The range of values of the delete edit distance operation that PSO has to select a value from.
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>insertValuesRange</tt>
| The range of values of the insert edit distance operation that PSO has to select a value from.
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
EditDistancePSOEDA</tt>
| <tt>substituteValuesRange</tt>
| The range of values of the substitute edit distance operation that PSO has to select a value from 
| N/A


|-
| <tt>eu.excitementproject.eop.core.<br />
component.distance.<br />
FixedWeightTokenEditDistance</tt>
| <tt>instances</tt>
| The component computes the distance between two strings using the tokens and fixed weights for the string edit operations. The instance specifies the value of a subsection, which contains 
the parameters needed to use this component. The instance to be used can be one of these 4:

<ol>
    <li>basic</li>
    <li>wordnet</li>
    <li>wikipedia</li>
    <li>wordnet,wikipedia</li>
</ol>

<tt>basic</tt> means that only the tokens will be used to compute the edit distance between T and H. <tt>wordnet</tt> means that the FixedWeightTokenEditDistance will use WordNet as an external resource to compute the edit distance between T and H. Use <tt>wikipedia</tt> if you want to compute the edit distance between T and H by considering the rules extracted from Wikipedia. <tt>wordnet,wikipedia</tt> can be used to combine the information provided by the two resources. However with FixedWeightTokenEditDistance the rules in WordNet and Wikipedia will be searched by using the tokens and not the lemmas as in the case of FixedWeightLemmaEditDistance. As a results the contribution of these resources could not be of relevance.

To be able to use this components, the LAP should provide token and part-of-speech annotations (Currently only TreeTagger provides this for all three languages, and TextPro for Italian).
| N/A

|-
| <tt>eu.excitementproject.eop.core.<br />
component.distance.<br />
FixedWeightLemmaEditDistance</tt>
| <tt>instances</tt>
| The component computes the distance between two strings using the lemmas and fixed weights for the string edit operations. The instance specifies the value of a subsection, which contains 
the parameters needed to use this component. The instance to be used can be one of these 4:

<ol>
    <li>basic</li>
    <li>wordnet</li>
    <li>wikipedia</li>
    <li>wordent,wikipedia></li>
</ol>

<tt>basic</tt> means that only the tokens will be used to compute the edit distance between T and H. <tt>wordnet</tt> means that the FixedWeightTokenEditDistance will use WordNet as an external resource to compute the edit distance between T and H. Use <tt>wikipedia</tt> if you want to compute the edit distance between T and H by considering the rules extracted from Wikipedia. <tt>wordnet,wikipedia</tt> can be used to combine the information provided by the two resources.

To be able to use this components, the LAP should provide token,lemma and part-of-speech annotations (Currently only TreeTagger provides this for all three languages, and TextPro for Italian).
| N/A

|-
| <tt>basic / wordnet / wikipedia</tt>
| <tt>stopWordRemoval</tt>
| Can be ''true'' or ''false'', and indicates to the distance computation component whether to filter stop words or not
| 

|-
| <tt>wordnet</tt>
| <tt>path</tt>
| The path to the particular WordNet resource used. The English WordNet is freely distributed and is included in the release. The Italian WordNet is also free but must be obtained through request from FBK. Details are provided in the [[Italian Lexical Resources|Doc for the Italian knowledge resources]]. GermaNet is properietary. Details about the resource and how to obtain it are provided in the [[GermanLexicalResources|Doc for the German knowledge resources]]
| WordNet has to been installed.


|-
| <tt>wikipedia</tt>
| <tt>path</tt>
| The path to the particular Wikipedia resource used. Italian and English Wikipedia can be used.
| Wikipedia has to been installed.



|}



