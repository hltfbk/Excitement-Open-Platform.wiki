
##Lexical
###Distributional Similarity

Distribution
* Redis database files
* Java interface: SimilarityStorageBasedLexicalResource
* License: MIT license
* Download: http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english

####Lin proximity-based

Distributional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying Lin's method [Lin 1998] on the Reuters RCV1 and RCV2 corpora, without dependency-based features. Top 1000 similarities were selected for each element.

About 28M rules.


####Lin dependency-based

Distributional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying Lin's method [Lin 1998] on the Reuters RCV1 and RCV2 corpora, with dependency-based features. Top 1000 similarities were selected for each element.

About 20M rules.

####Directional similarities, Reuters

Directional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying the balanced AP (bap) measure [Kotlerman et al. 2009, Kotlerman et al. 2010] on the Reuters RCV1 and RCV2 corpora, with dependency-based features. Top 1000 similarities were selected for each element.

About 10M rules for left side, and about 15M rules for right side.

#### Directional similarities, UkWAC

Directional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying the balanced AP (bap) measure [Kotlerman et al. 2009, Kotlerman et al. 2010] on the English UKWac corpus, with dependency-based features. Top 1000 similarities were selected for each element.

About 21M rules for left side, and about 33M rules for right side.

2.1.1.2	Wikipedia

Entailment rules for English nouns. The rules were extracted from Wikipedia, based on various indications – redirects, hyperlinks, categories, parenthesis at the title, inference from term definition, as described in Section 1.1. 

Distribution
•	MySQL tables
•	Java interfaces: WikiLexicalResource
•	About 11M rules
•	License: MIT License

2.1.2	Syntactic
2.1.2.1	DIRT, Reuters, Redis-based

Distributional similarity rules for English dependency paths (which appear at least 100 times in the corpus). The similarities were calculated by applying the DIRT method [Lin 1998] on the Reuters RCV1 and RCV2 corpora. Top 1000 similarities were selected for each element.

Distribution
•	Redis database file
•	Java interface:	SimilarityStorageBasedDIRTSyntacticResource
•	About 10M rules.
•	License: MIT license

2.1.2.2	Distributional Similarity with Global Constraints (Reverb), Redis-based

Distributional similarity rules for English predicates. The similarities were calculated by applying Berant's global optimization [Berant et al. 2013] on Reverb extractions [Fader et al. 2011].

Distribution
•	Redis database file
•	Java interface:	SimilarityStorageBasedDIRTSyntacticResource
•	License: MIT license
