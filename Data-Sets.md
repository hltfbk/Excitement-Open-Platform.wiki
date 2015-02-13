There are  a number of annotated data sets you can use for experimenting. Some of them are distributed with the EOP (i.e. RTE-3 data set for Bulgarian, English, German and Italian language) while others have to be downloaded separately due to their restrictive licence. All the data sets are distributed in RTE-3 style format that is fully compatible with the EOP.
```
<?xml version="1.0" encoding="UTF-8"?>
<entailment-corpus lang="EN">
        <pair id="1" entailment="ENTAILMENT" task="IE" >
                <t>The sale was made to pay Yukos' US$ 27.5 billion tax bill, Yuganskneftegaz was originally sold for US$ 9.4 billion to a little known company Baikalfina
nsgroup which was later bought by the Russian state-owned oil company Rosneft .</t>
                <h>Baikalfinansgroup was sold to Rosneft.</h>
        </pair>
        ................
        ................
        <pair id="800" entailment="ENTAILMENT" task="SUM" >
                <t>US Steel could even have a technical advantage over Nucor since one new method of steel making it is considering, thin strip casting, may produce highe
r quality steel than the Nucor thin slab technique.</t>
                <h>US Steel may invest in strip casting.</h>
        </pair>
</entailment-corpus>
```

#### Data Sets to be downloaded separately 

**SICK** (Marelli et al, 2014) is the data set that was used at [SemEval-2014](http://alt.qcri.org/semeval2014/task1/) for the two subtasks of (i) Relatedness (i.e., predicting the de-gree of semantic similarity between two sentences), and (ii) Entailment (i.e., detecting the entailment relation holding between two sentences). It consists of 9,840 English sentence pairs, built starting from two existing sets: the 8K ImageFlickr data
and the  SemEval 2012 STS MSR-Video Description data set. [download](http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/data-sets/SICK.zip)

**The EXCITEMENT English development data set** (Kotlerman et al, Submitted) contains email feedbacks sent by customers of a railway company where customers state reasons for dissatisfaction with the company. The data sets are structured along the two orthogonal dimensions of balanced-unbalanced and mix-pure. Balanced-unbalanced refers to the fact that the data set contains a comparable number of positive and negative examples (i.e., balanced) or not (i.e., unbalanced), while mix-pure regards the possibility to have the T-H pairs of a specific topic equally distributed between the dev-train and dev-test (i.e., mix) or only in dev-train or only in dev-test (i.e., pure). The data set is about to be released.
