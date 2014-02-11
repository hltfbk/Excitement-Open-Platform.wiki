==SQL-Based Resources

@TODO: The links for downloading the resources refer now to the old BIUTEE webpage. Refer to new Maven repository.

Some knowledge resources are stored as MySQL tables, provided as compressed <tt>.sql</tt> files. In order to use them:

# Download the resources from the links in the table below. Each file represents one MySQL schema, and may contain several knowledge resources. Note that you don't need to download them all, you may download only the schema files containing the resources you wish to use.
# Install the free SQL server [[MySQL|http://www.mysql.com]].
# Install its administration tool [[MySQL Workbench|http://dev.mysql.com/downloads/tools/workbench/]].
# Run the server.
# Connect to the server via MySQL Workbench, and in it:
## Create a user named <tt>db_readonly</tt>, with password <tt>BIUTEE</tt>: ''Users and Privileges --> Add Account''
## Import the schema files to the database: ''Data Import/Restore --> Import from Dump Project Folder --> (input folder path containing uncompressed <tt>.sql</tt> files) --> Load Folder Contents --> (select all required schemas) --> Start Import''
## Make sure user <tt>db_readonly</tt> has read (<tt>SELECT</tt>) privileges to all of the tables in the imported schemas.
# Define an [[BIUTEE#defining-environment-variables|environment variable]] named <tt>MYSQL</tt> with a value referring to the MySQL server address (name or IP address) and port. For example: <tt>dbsql.cs.biu.ac.il:3306</tt>.


{|
|-
! Schema Name
! Knowledge Resources in Configuration
! Schema Download
! File Size (Compressed)

|-
| BAP (Directional Similarity)
| <tt>BAP</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/bap-2.4.1-2012_05_31.sql.bz2]]
| 111 MB

|-
| Lin Similarity
| <tt>LIN_DEPENDENCY_ORIGINAL</tt>, <tt>LIN_PROXIMITY_ORIGINAL</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/lin-2.4.1-2012_05_31.sql.bz2]]
| 236 MB

|-
| Original DIRT
| <tt>ORIG_DIRT</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/original_dirt-2.4.1-2012_05_31.sql.bz2]]
| 55 MB

|-
| Wikipedia Knowledge Resource
| <tt>WIKIPEDIA</tt>
| [[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/BIU/wikikb/3/wikikb-3.bz2]]
| 214 MB

|-
| Binary Lin, Dependency Reuters
| <tt>BINARY_LIN</tt>, <tt>LIN_DEPENDENCY_REUTERS</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/distsim-2.4.1-2012_05_31.sql.bz2]]
| 2.4 GB

|-
| Framenet
| <tt>FRAMENET</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/framenet-2.4.1-2012_05_31.sql.bz2]]
| 228 KB

|-
| Geo (Geographical Knowledge Resource)
| <tt>GEO</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/geo-2.4.1-2012_05_31.sql.bz2]]
| 1.4 MB

|-
| ReVerb (Distributional Similarity with Global Constraints)
| <tt>REVERB</tt>
| [[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/reverb-2.4.1-2012_05_31.sql.bz2]]
| 161 MB

|}

##Redis-based Resources

###Distributional Similarity

Distribution
* Redis database files
* License: MIT license
* [[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english]]

####Lexical

Java interface: SimilarityStorageBasedLexicalResource

#####Lin proximity-based

Distributional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying Lin's method [Lin 1998] on the Reuters RCV1 and RCV2 corpora, without dependency-based features. Top 1000 similarities were selected for each element.

About 28M rules.


#####Lin dependency-based

Distributional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying Lin's method [Lin 1998] on the Reuters RCV1 and RCV2 corpora, with dependency-based features. Top 1000 similarities were selected for each element.

About 20M rules.

#####Directional similarities, Reuters

Directional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying the balanced AP (bap) measure [Kotlerman et al. 2009, Kotlerman et al. 2010] on the Reuters RCV1 and RCV2 corpora, with dependency-based features. Top 1000 similarities were selected for each element.

About 10M rules for left side, and about 15M rules for right side.

##### Directional similarities, UkWAC

Directional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying the balanced AP (bap) measure [Kotlerman et al. 2009, Kotlerman et al. 2010] on the English UKWac corpus, with dependency-based features. Top 1000 similarities were selected for each element.

About 21M rules for left side, and about 33M rules for right side.

#### Syntactic

Java interface:	SimilarityStorageBasedDIRTSyntacticResource

##### DIRT, Reuters, Redis-based

Distributional similarity rules for English dependency paths (which appear at least 100 times in the corpus). The similarities were calculated by applying the DIRT method [Lin 1998] on the Reuters RCV1 and RCV2 corpora. Top 1000 similarities were selected for each element.

About 10M rules.

#####Distributional Similarity with Global Constraints (Reverb), Redis-based

Distributional similarity rules for English predicates. The similarities were calculated by applying Berant's global optimization [Berant et al. 2013] on Reverb extractions [Fader et al. 2011].

