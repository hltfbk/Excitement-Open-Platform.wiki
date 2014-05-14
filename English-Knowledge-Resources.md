###SQL-Based Resources

@TODO: The links for downloading the resources refer now to the old BIUTEE webpage. Refer to new Maven repository.

Some knowledge resources are stored as MySQL tables, provided as compressed **.sql** files. In order to use them:

* Download the resources from the links in the table below. Each file represents one MySQL schema, and may contain several knowledge resources. Note that you don't need to download them all, you may download only the schema files containing the resources you wish to use.
* Install the free SQL server [[MySQL|http://www.mysql.com]].
* Install its administration tool [[MySQL Workbench|http://dev.mysql.com/downloads/tools/workbench/]].
* Run the server.
* Connect to the server via MySQL Workbench, and in it:
 * Create a user named **db_readonly**, with password **BIUTEE**: ''Users and Privileges --> Add Account''
 * Import the schema files to the database: ''Data Import/Restore --> Import from Dump Project Folder --> (input folder path containing uncompressed **.sql** files) --> Load Folder Contents --> (select all required schemas) --> Start Import''
 * Make sure user **db_readonly** has read (**SELECT**) privileges to all of the tables in the imported schemas.
* Define an [[environment variable|https://github.com/hltfbk/Excitement-Open-Platform/wiki/BIUTEE#wiki-defining-environment-variables]] named **MYSQL** with a value referring to the MySQL server address (name or IP address) and port. For example: **dbsql.cs.biu.ac.il:3306**.

<table border="1">
<tr>
<td><b>Schema Name</b></td><td><b>Knowledge Resources in Configuration</b></td><td><b>Schema Download</b></td><td><b>File Size (Compressed)</b></td>
</tr>
<tr>
<td>BAP (Directional Similarity)</td><td><b>BAP</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/bap-2.4.1-2012_05_31.sql.bz2]]</td><td>111 MB</td>
</tr>
<tr>
<td>Lin Similarity</td><td><b>LIN_DEPENDENCY_ORIGINAL<br>LIN_PROXIMITY_ORIGINAL</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/lin-2.4.1-2012_05_31.sql.bz2]]</td><td>236 MB</td> 
</tr>
<tr>
<td>Original DIRT</td><td><b>ORIG_DIRT</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/original_dirt-2.4.1-2012_05_31.sql.bz2]]</td><td>55 MB
</td>
</tr>
<tr>
<td>Wikipedia Knowledge Resource</td><td><b>WIKIPEDIA</b></td><td>[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/BIU/wikikb/2.4.1]]</td><td>214 MB</td>
</tr>
<tr>
<td>Binary Lin, Dependency Reuters</td><td><b>BINARY_LIN<br>LIN_DEPENDENCY_REUTERS</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/distsim-2.4.1-2012_05_31.sql.bz2]]</td><td>2.4 GB</td>
</tr>
<tr>
<td>Framenet</td><td><b>FRAMENET</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/framenet-2.4.1-2012_05_31.sql.bz2]]</td><td>228 KB</td>
</tr>
<tr>
<td>Geo (Geographical Knowledge Resource)</td><td><b>GEO</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/geo-2.4.1-2012_05_31.sql.bz2]]</td><td>1.4 MB</td>
</tr>
<tr>
<td>ReVerb (Distributional Similarity with Global Constraints)</td><td><b>REVERB</b></td><td>[[Download|http://u.cs.biu.ac.il/~nlp/downloads/biutee/ver-2.4.1/db/reverb-2.4.1-2012_05_31.sql.bz2]]</td><td>161 MB</td>
</tr>
</table>

###Redis-based Resources

####Distributional Similarity

Distribution
* Redis database files
* License: MIT license

#####Lexical

Java interface: SimilarityStorageBasedLexicalResource

######Lin proximity-based

Distributional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying Lin's method [Lin 1998] on the Reuters RCV1 and RCV2 corpora, without dependency-based features. Top 1000 similarities were selected for each element.

About 57M rules.

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/reuters-lin-proximity.tar.gz]]

######Lin dependency-based

Distributional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying Lin's method [Lin 1998] on the Reuters RCV1 and RCV2 corpora, with dependency-based features. Top 1000 similarities were selected for each element.

About 58M rules.

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/reuters-lin-dependency.tar.gz]]

######Directional similarities, Reuters

Directional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying the balanced AP (bap) measure [Kotlerman et al. 2009, Kotlerman et al. 2010] on the Reuters RCV1 and RCV2 corpora, with dependency-based features. Top 1000 similarities were selected for each element.

About 53M rules for left side, and about 43M rules for right side.

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/reuters-bap.tar.gz]]

###### Directional similarities, UkWAC

Directional similarity rules for English nouns, adjectives, adverbs, and verbs (which appear at least 10 times in the corpus). The similarities were calculated by applying the balanced AP (bap) measure [Kotlerman et al. 2009, Kotlerman et al. 2010] on the English UKWac corpus, with dependency-based features. Top 1000 similarities were selected for each element.

About 21M rules for left side, and about 33M rules for right side.

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/ukwac-bap.tar.gz]]

##### Syntactic

Java interface:	SimilarityStorageBasedDIRTSyntacticResource

###### DIRT, Reuters, Redis-based

Distributional similarity rules for English dependency paths (which appear at least 100 times in the corpus). The similarities were calculated by applying the DIRT method [Lin 1998] on the Reuters RCV1 and RCV2 corpora. Top 1000 similarities were selected for each element.

About 10M rules.

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/reuters-dirt.tar.gz]]

######Distributional Similarity based on Reverb dataset, Redis-based

Distributional similarity rules for English predicates, based on Reverb extractions [[[Fader et al. 2011|http://aclweb.org/anthology//D/D11/D11-1142.pdf]]].

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/reverb.tar.gz]]

######Framenet, Redis-based

Rules for English predicates, based on the [[FrameNet database|https://framenet.icsi.berkeley.edu/fndrupal/]], extracted by the method of [[[Ben Aharon et al. 2010|http://u.cs.biu.ac.il/~dagan/publications/Ben%20Aharon-etal_ACL10.pdf]]].

[[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/framenet.tar.gz]]

####Wikipedia

Distribution:
* Redis database file
* License: MIT license
* Java interface: eu.excitementproject.eop.lexicalminer.redis.RedisBasedWikipediaLexicalResource
* [[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/wiki3.redis.tar.gz]]

####Geo (Geographical Knowledge Resource)

Distribution:
* Redis database file
* License: MIT license
* Java interface: eu.excitementproject.eop.core.component.lexicalknowledge.geo.RedisBasedGeoLexicalResource
* [[Download|http://hlt-services4.fbk.eu:8080/artifactory/simple/private-internal/eu/excitementproject/eop-resources/english/geo.tar.gz]]
